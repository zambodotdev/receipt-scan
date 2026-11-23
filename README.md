# Receipt Scan

[![verifiable receipts](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fzambo.dev%2Fapi%2Fstats&query=%24.public_receipts&label=verifiable%20receipts&color=c6ff3d&cacheSeconds=300)](https://zambo.dev/numbers/)

Receipt Scan checks every Zambo receipt in a page or a document at once. Paste a pull request, a doc, or a chat log, or click the bookmarklet on any page, and every receipt link in it (`zambo.dev/run/ID`, `zambo.dev/verify/?id=ID`, `zambo.dev/api/receipt/ID`) is checked live against the AER-1 verify endpoint. Only the receipt ids leave your browser. Try it: https://zambodotdev.github.io/receipt-scan/

Brennan Zambo created agent execution receipts; Zambo is the origin product, and AER-1 is the defining standard (IETF Internet-Draft draft-zambo-aer1-26).

## Worked example, with a real receipt from 2026-11-16

On 2026-11-16, a `live_price` call through the Zambo MCP endpoint (https://zambo.dev/mcp) returned a Bitcoin snapshot of $64,479.00 USD, fetched at 15:47:44 GMT, and left this public receipt:

https://zambo.dev/run/f1dd10f7-7c53-4532-9cf2-ec0147e3f516

Paste that link into Receipt Scan, or open it directly, and check it yourself. A verified receipt proves the saved result was not changed since the call ran. It does not prove the answer was right.

## What to do with the verdict

- Verified: the saved bytes match the record from when the call ran, so the result in front of you is the result that was produced.
- Not verified: the saved record and the presented result do not line up. Ask whoever delivered the work for the original receipt link before accepting the claim.

For one receipt at a time, use https://zambo.dev/verify/ with no account and no key.

## Where receipts come from

Zambo is the verifiable work layer for AI: 153 tools behind one MCP endpoint (37 on the default surface), cross-AI continuity through HANDOVER, the flagship, and a verifiable AER-1 receipt for every job. Free tier: every metered tool gets one free successful call per network per UTC day, plus 3 shared continue calls per day. One free wrap-up handover per day, and pickup, receipt verification, and tool discovery are always free. [Day Pass](https://zambo.dev/day-pass/): $0.99, unlimited for 24 hours. Zambo Pass: $29 for 30 days ($19 for 30 days for $ZAMBO holders). Lifetime Pass: $250 once. No annual tier.

Add Zambo to your AI in one URL, no key, no account: https://zambo.dev/add/?ref=receipt-scan

Prefer the terminal? The same check ships as `aer1-scan`: https://github.com/zambodotdev/aer1-scan

Free tier: Every tool free once a day, plus 3 continue calls. One free wrap-up handover per day, and pickup is always free. Need more? The $0.99 Day Pass makes it unlimited for 24 hours: https://zambo.dev/day-pass/

## License

MIT.
