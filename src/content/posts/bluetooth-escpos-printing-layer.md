---
title: One ESC/POS Layer for Many Bluetooth Receipt Printers
date: 2026-12-18
description: "How an Android POS printed receipts and KOTs across different thermal printer vendors by separating ESC/POS command generation from Bluetooth transport."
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

# One ESC/POS Layer for Many Bluetooth Receipt Printers

Restaurant billing and FMCG billing both need to print receipts and kitchen order tickets. Android devices. Bluetooth thermal printers from different vendors. Quick printing across all of them was the hard part.

Tap print, get paper. Simple on the surface. Under it, every printer vendor handles Bluetooth connections and print jobs a little differently.

## Separate commands from transport

Most printers understand ESC/POS. Text formatting, alignment, bold, character size, line feeds, barcodes, QR codes, paper cutting.

The mistake would have been putting vendor print code inside every bill page. Instead:

- Encoder turns bill and KOT data into ESC/POS bytes.
- Printer service handles the device connection and writes bytes.
- Printer settings store the selected device and behavior per billing terminal.

Encoding is shared. Bill data has store name, items, quantities, taxes, totals, KOT details. Reprint reuses the same encoder instead of building a separate path. Paper cut commands go in where the printer supports them.

The Angular assets include an ESC/POS encoder library, and the app exposes printing services around it. Bills, KOTs, room bills all go through the same encoder. No screen assembles its own bytes.

Why separate them? Because the printer layer fails more often than the bill logic. A printer can be off, out of paper, out of range, or connected to another device. If encoding is mixed with Bluetooth writes, a failed print turns into a failed bill flow. Separate encoding means the receipt is a pure transformation. Transport can fail and retry the bytes.

## Vendor differences are real

ESC/POS is common. Bluetooth device handling is not.

We read how each manufacturer handled print jobs and how ESC/POS encoding worked on their devices. Some needed different initialization or connection handling. Some wanted the job sent in particular chunks. Some behaved differently around cutting or formatting. The printer layer hides those quirks behind one service.

Pairing is part of the product too. What if a restaurant uses the same tablet with a different printer later? Printer selection lives in settings, not hardcoded. The POS stores the configured printer and reuses it for bills and KOTs. Settings lets the operator choose and test the printer.

There are also printer settings per menu or terminal in the backend. That matters in a restaurant with multiple counters. The counter near the kitchen may have a different printer from the cash counter. Settings need to follow the terminal, not a global config.

## Printing can fail

Printing is a side effect, and side effects fail.

Because the job is encoded before transport, it can be retried. A failed print does not need to reopen or recalculate the bill. The reprint UI sends the same encoded job again. KOT reprint follows the same path.

The pages do not know about ESC/POS at all. The bill component passes a structured bill or KOT object to the printing service. The service formats it, sends bytes to the configured printer, and returns success or failure.

Reprint is a first-class operator action. Staff can reprint a KOT without touching the bill state. A kitchen ticket might print badly or get lost, and the fix should not be editing an order.

## What I would tell someone building this

Encode once. Do not let each screen build print commands. If every page formats its own receipt, a change in layout becomes a hunt through the UI.

Separate encoder from transport. Do not mix ESC/POS bytes with Bluetooth socket handling. The encoder can be tested without a printer. Transport can fail without corrupting the bill.

Store printer config per terminal. Do not hardcode a device address. Tablets get replaced, printers get swapped, and each counter may use a different model.

Include paper cut and feed commands. Do not assume the printer cuts automatically. Different models treat end-of-job differently.

Make reprint a first-class action. Do not make staff re-open the bill and print again from scratch. Reprint sends the stored job to the configured printer.

Test on more than one printer vendor. Do not test with one model and assume all ESC/POS printers behave the same. Bluetooth and firmware differences show up in weird ways.

Handle connection failures visibly. Do not fail silently. If the printer is offline, the operator needs to know before the customer is standing there.

Bluetooth printing on Android is still not a clean abstraction. Permissions, pairing state, device behavior remain operational concerns. The application code stopped carrying those concerns, which was the point.

The useful pattern: treat the printer as a driver, not part of checkout. Build the receipt bytes once, send them through a transport that can fail, and let the operator reprint when it does.
