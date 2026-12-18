---
title: Implementing End-to-End Encryption with Pre-Key Bundles
date: 2026-12-18
description: "Notes from building a Signal-style messaging protocol from scratch: offline session setup, pre-key lifecycle, and Android delivery."
author: Kumar Saptam
tags:
- backend
- technology
featured: false
social: [
    {
        icon: "ri-twitter-fill",
        path: "https://twitter.com/kumar_saptam",
    },
    {
        icon: "ri-linkedin-fill",
        path: "https://www.linkedin.com/in/kumar-saptam/",
    },
    {
        icon: "ri-github-fill",
        path: "https://github.com/sapython",
    }
]
---

# Implementing End-to-End Encryption with Pre-Key Bundles

The encrypted messaging platform had one requirement that shaped everything: two people should be able to start an end-to-end encrypted chat even when one device is offline.

The backend was microservices in Go, gRPC between services, Flutter and web clients. Picking a cipher was not the hard part. Implementing the Signal protocol state machine from scratch and keeping key state correct across devices, restarts, and offline periods was the hard part.

## Normal key exchange does not work here

Let's say Alice and Bob are both online. Alice sends a request. Bob responds. Both derive a secret. Fine.

Now let's say Bob is asleep, out of network, or his phone has not synced yet. Alice still needs to send the first message now. What then?

Pre-key bundles. Each user publishes public keys ahead of time. When someone wants a session, the server returns a bundle. The sender derives a session key and encrypts the first message without the recipient being online.

Our protobuf has the bundle fields directly:

```proto
message UploadPreKeyBundleRequest {
  string preKey = 1;
  string signature_preKey = 2;
  string pqkemPreKey = 3;
  string signature_pqkemPreKey = 4;
  repeated OneTimeCurvePreKeys oneTimeCurvePreKeys = 5;
  repeated OneTimePqkemPreKeys oneTimePqkemPreKeys = 6;
}
```

Signed identity/pre-key pair, a post-quantum KEM pre-key, plus batches of one-time curve and KEM pre-keys. Each one-time key is signed and has an identifier, so the sender can tell the recipient which keys were used.

The bundle also carries the sender identity keys and an identifier in the response. When the first message goes out, it includes the sender identity public key, an ephemeral public key, a KEM ciphertext, the encrypted body, and the identifiers of the one-time pre-keys that were consumed. The recipient needs all of that to derive the same session secret without Bob having been online at session creation time.

## What the server does

The server never reads messages. It manages key material and delivery state.

The gRPC `Chat` service has `UploadPreKeyBundle`, `GetPreKeyBundle`, `IsPreKeyBundleEnough`, `NewChatSessions`, `NewMessages`, `SendInitialMessage`, `NewChat`, and `SendMessage`. There is also identity key upload and device token update. The first message carries the sender identity key, an ephemeral public key, a KEM ciphertext, the encrypted body, and the identifiers of the one-time pre-keys used to build the session.

Pre-key rules that matter:

- Fetch a bundle only if it is not expired.
- Fetching marks it expired, so a one-time pre-key is not handed out twice.
- `IsPreKeyBundleEnough` reports low pre-key count and returns expired identifiers.
- Null out used key fields after consumption instead of leaving stale material around.
- Delete expired bundles by identifier when the client uploads fresh ones.

Why those rules? Because reuse desyncs keys. If two senders get the same one-time pre-key, the two sides derive different session state. If expired bundles stay in the pool, senders build sessions against dead keys. If a client runs out and nobody notices, new chats stall. Bundle exhaustion had to be part of the protocol, not an ops afterthought.

On the server, the key manager separates valid and expired bundles. Fetching one bundle marks it expired, and the client can ask which bundles ran out. Nullifying key fields leaves the record but removes the key material. That is useful when you want to know a bundle existed without keeping the keys around.

## Android delivery

Android had its own failure modes. A message could encrypt correctly and still arrive late, arrive twice, or arrive with keys out of order.

Clients subscribe to server-streaming RPCs for new sessions and messages instead of polling. The server tracks the device token, so it knows which device a session belongs to. When a sender creates a session, the recipient gets the session header and ephemeral key over `NewChatSessions`. Regular messages come over `NewMessages`. The mobile client writes session state before it processes the message body. That way a restart does not leave the decryption ratchet half-applied.

First message flow:

1. Sender calls `GetPreKeyBundle` for the recipient.
2. Sender derives the shared secret from identity key, signed pre-key, and one consumed one-time pre-key.
3. Sender calls `SendInitialMessage` with ciphertext and consumed key identifiers.
4. Server stores the envelope for the recipient device.
5. Recipient reconnects, gets session material and message, derives the same secret, and deletes the used one-time pre-key from its store.

The recipient does not need to be online at step one. It only needs the session state saved durably before acknowledgement.

Why store before processing? Let's say the app decrypts the body, starts updating UI, and dies before saving the ratchet state. On restart, the message may be processed again with an old key state. The other side already advanced. Now the session is out of sync. Saving state first makes the local side durable before the side effect.

## What went wrong without the rules

The bugs showed up as delivery problems and key problems at the same time.

A message looked delivered but could not decrypt on another device. That usually meant the sender and recipient had different session state. One-time pre-key reuse caused it. The fix was to mark the bundle consumed on fetch and track identifiers so the recipient deletes exactly the keys used.

A new chat stalled for one user. The user had no valid pre-key bundles left. Nothing was failing at the protocol level. There was simply no bundle to fetch. `IsPreKeyBundleEnough` and expired identifiers made that visible so the client could upload more.

A phone restart broke an existing session. The ratchet state was in memory or written after the message body was processed. Writing the session state first fixed the restart path.

These are not crypto failures. They are lifecycle failures. That was most of the work.

## What I would tell someone doing this

Do not invent new crypto primitives. The primitives were standard. The bugs live in the state around them. Use known algorithms and spend your time on key lifecycle.

Consume one-time pre-keys exactly once. Do not trust the client to remember. The server marks a bundle expired when it hands it out, and the recipient deletes the used key. If either side gets lazy, keys desync.

Check exhaustion before the client runs out. Do not wait for a failed session. `IsPreKeyBundleEnough` exists so the client can upload a fresh batch early.

Write the session state before processing the message body. If the app dies between decryption and storage, a restart replays the message with a ratchet in the wrong state. Store first, then process.

Stream the events. Polling was not good enough for delivery on mobile. Server streaming for new sessions and messages keeps the device in sync when the network comes back.

Test the offline case directly. Start a chat with the recipient's app closed, kill the sender mid-flow, restart the receiver, and check that the first message still decrypts. If that flow is not tested, key desync will find you later.

Test exhaustion too. Upload a small batch of one-time pre-keys, consume them all, and verify the client gets the signal before a new session fails.

I feel the pre-key bundle was the piece that made offline E2E work. The exhaustion check and expiry rules were the piece that kept it working.
