<div align="center">

# eveses.

**We verify. You ship.**

Phone numbers and OTP in three lines. eSIM, proxies, temp email and captcha solving behind the same wallet and the same API.

[Website](https://eveses.com) · [Docs](https://eveses.com/docs) · [API](https://api.eveses.com/docs) · [Status](https://eveses.com/status) · [Changelog](https://eveses.com/changelog) · [Telegram](https://t.me/evesescom)

</div>

---

### What we ship

| Product | What it does |
| --- | --- |
| **SMS & Numbers** | Real carrier numbers in 190+ countries for OTP on 600+ services. Activations and rentals. Auto-refund if no SMS arrives. |
| **eSIM** | Mobile data plans, bought from the same wallet. |
| **Proxies** | Residential (per GB) and static ISP, datacenter, IPv6 and mobile (per IP). |
| **Web Unblocker** | Request-credit bundles for a headless-browser unblocking proxy. |
| **Temp email** | Temporary inboxes with an API to read incoming messages. |
| **Captcha solving** | reCAPTCHA and other captcha types. Pay only for solved tasks. |

One wallet, one API key, idempotent JSON, HMAC-signed webhooks. Top up in crypto or by card from $1.

### Official SDKs

| Language | Install | Repo |
| --- | --- | --- |
| TypeScript / JavaScript | `npm install @eveses/sdk` | [js-sdk](https://github.com/evesescom/js-sdk) |
| Python | `pip install eveses` | [python-sdk](https://github.com/evesescom/python-sdk) |
| PHP | `composer require eveses/sdk` | [php-sdk](https://github.com/evesescom/php-sdk) |
| Go | `go get github.com/evesescom/go-sdk` | [go-sdk](https://github.com/evesescom/go-sdk) |

All four SDKs expose the same surface: `numbers`, `wallet`, `proxy`, `webUnblocker`, `emails`, `captcha`, `orders`, `pricing`, `quotas`, `me` and webhook verification.

### Three lines

```ts
import { Eveses } from '@eveses/sdk';

const client = new Eveses({ apiKey: process.env.EVESES_API_KEY! });
const order = await client.numbers.create({ country: 'ua', service: 'telegram' });
```

### Numbers we like

**2.1 s** median OTP delivery · **190+** countries · **600+** services · **$1** minimum top-up

### Find us

[eveses.com](https://eveses.com) · [Telegram](https://t.me/evesescom) · [X](https://x.com/eveses) · [YouTube](https://youtube.com/@evesescom) · [Instagram](https://instagram.com/evesescom) · [TikTok](https://www.tiktok.com/@evesescom) · [Facebook](https://facebook.com/evesescom) · Support bot [@Evesesbot](https://t.me/Evesesbot)
