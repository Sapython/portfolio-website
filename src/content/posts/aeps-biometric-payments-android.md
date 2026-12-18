---
title: "AEPS Biometric Payments on Android: Drivers, Device Quirks, and Security"
date: 2026-12-18
description: "What it took to run Aadhaar-enabled biometric payments on multiple Android devices, from a Capacitor RD Service bridge to server-side request security."
author: Kumar Saptam
tags:
- backend
- web-development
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

# AEPS Biometric Payments on Android: Drivers, Device Quirks, and Security

The AEPS payment app handled Aadhaar-enabled balance enquiries and cash withdrawals on Android. Ionic, Angular, Capacitor, and a Python service in front of the upstream AEPS provider.

The payment form was not hard. Making biometric capture work across different Android fingerprint devices while keeping the transaction path secure was hard.

## Device support is its own project

AEPS biometric capture goes through the RD Service installed on the Android device. Manufacturers implement it differently. Discovery, request format, response XML, error behavior. All different. We had to support multiple device families behind one app.

The Capacitor bridge is small. The TypeScript side registers an `RdService` plugin with two calls:

```ts
interface RdServicePlugin {
  getDeviceInfo(): Promise<{ value: string }>;
  getFingerPrint(options: {
    type: "morpho" | "mantra" | "mantraIris" | "startek";
  }): Promise<{ fingerprint: string }>;
}
```

On Android, the Java plugin calls the main activity and keeps the Capacitor call alive until the RD Service responds. The result comes back as a fingerprint payload. The Angular page parses it as XML and validates it before continuing.

Why keep the call alive? The RD Service is asynchronous and can take seconds. If the Capacitor promise resolves immediately, the UI thinks the scan failed while the device is still capturing. The static call reference is resolved later when the device sends data back. That is not the prettiest bridge, but it matches how the hardware behaves.

The real work was reading vendor docs and matching behavior. A device that returns a capture with an error code inside the XML is not a successful scan. A device that never calls back is not a failure until the bridge times out. The Angular page validates Aadhaar format, mobile number, amount, and location before it asks the device for a fingerprint. Why? No point asking someone to scan a finger only to reject the form after.

The app collects geolocation as part of the transaction. AEPS needs location context, so the client gets coordinates and attaches them to the request. If location is unavailable, the form goes back home instead of leaving a half-filled transaction open.

## Security belongs on the server

The payment path has Aadhaar numbers, bank details, biometric payloads, and amounts. The app should not decide how that data is protected.

The server owns the provider integration and encrypts the request envelope before sending upstream. The app sends transaction data to our service. The service builds the upstream payload, adds auth headers, and handles the response. The Android client never holds provider secrets.

That split also made multi-device support easier. Device layer makes a capture payload. Angular validates the transaction fields. Python service handles provider fields, encryption, and logging. One job per layer.

The server also has validation of its own. Missing latitude, longitude, mobile number, reference number, Aadhaar number, bank ID, or fingerprint data returns a 400 before any provider call. The request includes the transaction type and merchant code. The client initiates the request, but the server decides the payload shape.

The provider response is not always JSON. Sometimes it is a plain string. The service checks the content type and returns a structured path for JSON responses and a fallback for non-JSON. Payment code needs to deal with both because upstream providers do not always behave like your typed client expects.

## What broke across devices

The failures were not about encryption. They were about device integration.

- A device returned a payload with an error code inside the XML. It looked like data if you only checked for a string.
- A device did not call back within the expected time. The app waited forever until a timeout was added.
- Different devices used different request types or response formats. The plugin interface had to carry the device type.
- The fingerprint scan happened before form validation. Users got a scan prompt and then a validation error. Moving validation earlier fixed that.

None of those bugs show up in a unit test with a mock plugin. They show up when someone pairs a different fingerprint reader.

## What I would tell someone building this

Read each vendor's docs. Do not write a generic abstraction from memory. Behavior is not uniform. Guessing from one device breaks another.

Put the device differences behind one plugin. Do not leak `morpho` or `mantra` branches into every page. One `RdService` interface keeps the app code clean.

Keep the async call alive until the RD service responds. Do not resolve early. The fingerprint arrives later.

Validate the form before the scan. Do not waste a biometric prompt on a bad Aadhaar number or invalid amount.

Treat XML error codes as failures. Do not assume a non-empty payload means success. Parse the response and check the error code.

Keep provider secrets and encryption on the server. Do not embed keys in the Android app. The client does capture. The server does payment construction, auth, and encryption.

Validate on the server too. Do not trust the mobile client to send every field. Missing fields should fail before the provider call.

Log what matters without dumping sensitive payloads. Payments need audit context, not raw Aadhaar and biometric data in logs.

The app ended up with one Capacitor plugin, one transaction service, and device types behind the plugin. The messy part is the device layer. That is where it belongs.
