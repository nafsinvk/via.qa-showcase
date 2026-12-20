# via.qa

**Free, privacy-first web tools on AWS: a link shortener, a QR code generator and file compressors.**

| Tool | What it is |
|---|---|
| [via.qa](https://via.qa) | A URL shortener built so that abuse cannot run up the bill |
| [qr.via.qa](https://qr.via.qa) | A QR code generator and reader with logos and custom styles, which runs entirely in the browser |
| [tiny.via.qa](https://tiny.via.qa) | Video, PDF and image compressors that run entirely in the browser, with nothing uploaded |

> This repository is a public overview of the three tools and their architecture. The source code is private.

## via.qa: the link shortener

- 100 new links a month per account, unlimited clicks, and email verification before the first link.
- Short links set no cookies, store no visitor IPs and send no referrer.
- Editable destinations, a QR code per link, a safety preview page, expiry, link passwords and app-store routing.
- An admin dashboard with usage, user management, an abuse review queue and CSV export.
- Roughly **$15 a month** to run at launch scale, with **under $2 of exposure** to a botnet attack before the cost circuit breaker trips.

```mermaid
flowchart LR
    V["Visitor"] --> CF["Cloudflare"]
    CF --> CDN["CloudFront<br/>+ WAF rate rules<br/>+ edge path guard"]
    CDN --> R["Redirect Lambda<br/>one table read → 302"]
    R --> DB[("DynamoDB")]
    CDN --> APP["App (S3)<br/>no framework, no build step"]
    APP --> API["API Lambdas<br/>links, quotas, admin"]
    API --> DB
    API --> SAFE["Link safety<br/>Safe Browsing, DNS blocklists,<br/>phishing signatures"]
    LOGS["CloudFront logs"] --> ROLL["Nightly roll-up Lambda<br/>click analytics"]
    BRK["Cost circuit breaker"] -. clamps .-> CDN
```

Engineering highlights:

- **Economic denial-of-service is treated as the main threat.** WAF rate limiting, an edge function that rejects malformed paths before any compute runs, and a circuit breaker that clamps spending if traffic spikes.
- **Every destination is screened** against Google Safe Browsing, DNS blocklists and phishing signatures. Each new or changed destination is fetched once and checked again, and every active link is re-scanned weekly.
- **Analytics come from CDN logs**, not from tracking scripts on the redirect path.
- **Nine CDK stacks**, one per concern, and a test suite of about 480 checks that make no AWS calls.

## qr.via.qa: the QR code generator and reader

- **No backend at all.** There's no API, database or cookie. Encoding, styling and export all happen client-side, served from S3 and CloudFront.
- **One renderer, two outputs.** SVG and PNG come from the same paths, so the two downloads can't drift apart.
- **Scan check.** Every design is decoded again in the browser with ZXing (WebAssembly) to confirm it still scans.
- **Privacy you can check.** The camera reader shows a live meter of every network request the page makes while scanning, and it works in airplane mode.
- Separate pages for URL, WhatsApp, Wi-Fi, vCard, email, SMS, location and UTM codes, in English and Arabic.

## tiny.via.qa: the browser-only compressors

- **Video:** WebCodecs with the device's hardware encoder, producing MP4 (H.264 + AAC). A WebAssembly AAC encoder covers browsers without one, isolated by a Trusted Types policy.
- **PDF:** the images inside a PDF are shrunk while text, fonts and links are kept exactly as they were.
- **Images:** bulk JPEG, PNG and WebP compression with location and camera metadata stripped.
- The only server-side piece is an anonymous usage counter (Lambda + DynamoDB).

## Shared platform

Each tool lives in its own repository with its own AWS stacks. The only resource they share is one web ACL. All three are fronted by Cloudflare and served by CloudFront.

## Stack

TypeScript · AWS CDK · Lambda · DynamoDB · CloudFront · CloudFront Functions · WAF · S3 · Cognito · SES · WebCodecs · WebAssembly · Cloudflare · GitHub Actions

## Author

Built and run by [Nafsin Vattakandy](https://www.linkedin.com/in/nafsin).
