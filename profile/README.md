<a href="https://www.springedge.com"><img src="https://raw.githubusercontent.com/spring-edge/.github/main/profile/banner.png" alt="SpringEdge: SMS and WhatsApp for Indian businesses, from your code or the software you already run" width="100%"></a>

<p align="center">
  <a href="https://www.springedge.com"><b>springedge.com</b></a> ·
  <a href="https://github.com/spring-edge/springedge-api">Try the API in Postman</a> ·
  <a href="#sdks">SDKs</a> ·
  <a href="#integrations">Integrations</a> ·
  <a href="#support">Support</a>
</p>

SpringEdge is a bulk SMS service provider and WhatsApp Business API provider in India. Since 2014 we have helped 5,000+ businesses send OTPs, order updates, invoices and reminders on DLT-registered sender IDs and templates, with a delivery report for every message. SMS and WhatsApp go through the same account and the same API key.

This is where our open-source code lives: official SDKs, API collections, and free add-ons for the software Indian businesses already use.

## Pick your starting point

| You want to | Start here |
|---|---|
| Send from your own app | An [SDK](#sdks) for Java, Node.js, Python or PHP |
| Try the API without writing code | [springedge-api](https://github.com/spring-edge/springedge-api): Postman collections, OpenAPI 3.1 and curl examples |
| Send from your store, ERP, CRM or billing software | A ready-made [integration](#integrations), no code needed |

You need a SpringEdge account and an API key (SpringEdge panel → Developers → API Keys).

## SDKs

One library per language, each covering **SMS** and **WhatsApp**: DLT SMS with sender IDs and templates, WhatsApp templates, media and buttons, delivery status and signed webhooks. All four follow the same spec and pass the same shared test cases, with no runtime dependencies.

| Language | Repository | Runs on |
|---|---|---|
| Java | [springedge-java](https://github.com/spring-edge/springedge-java) | Java 8+ |
| Node.js / TypeScript | [springedge-node](https://github.com/spring-edge/springedge-node) | Node.js 18+ |
| Python | [springedge-python](https://github.com/spring-edge/springedge-python) | Python 3.10+ |
| PHP | [springedge-php](https://github.com/spring-edge/springedge-php) | PHP 7.4 to 8.4 |

Each repository's README has install steps and a full SMS and WhatsApp guide. Sending your first SMS looks like this:

<details open>
<summary><b>Node.js</b></summary>

```js
import { SpringEdge } from 'springedge';

const springEdge = new SpringEdge({ apiKey: process.env.SPRINGEDGE_API_KEY, sender: 'SEDEMO' });
const r = await springEdge.sms.send('98765 43210', 'Your OTP is 482913. Do not share it.');
console.log(r.messageIds);
```
</details>

<details>
<summary><b>Python</b></summary>

```python
import os
from springedge import SpringEdge

spring_edge = SpringEdge(os.environ["SPRINGEDGE_API_KEY"], sender="SEDEMO")
r = spring_edge.sms.send("98765 43210", "Your OTP is 482913. Do not share it.")
print(r.message_ids)
```
</details>

<details>
<summary><b>PHP</b></summary>

```php
use SpringEdge\SpringEdge;

$springEdge = new SpringEdge(['apiKey' => getenv('SPRINGEDGE_API_KEY'), 'sender' => 'SEDEMO']);
$r = $springEdge->sms()->send('98765 43210', 'Your OTP is 482913. Do not share it.');
print_r($r->getMessageIds());
```
</details>

<details>
<summary><b>Java</b></summary>

```java
import com.springedge.SpringEdge;
import com.springedge.sms.SmsSendResult;

SpringEdge springEdge = SpringEdge.builder(System.getenv("SPRINGEDGE_API_KEY")).sender("SEDEMO").build();
SmsSendResult r = springEdge.sms().send("98765 43210", "Your OTP is 482913. Do not share it.");
System.out.println(r.getMessageIds());
```
</details>

<details>
<summary><b>curl</b></summary>

```bash
curl -s https://web.springedge.com/api/web/send \
  --data-urlencode "apikey=$SPRINGEDGE_API_KEY" \
  --data-urlencode "sender=SEDEMO" \
  --data-urlencode "to=919876543210" \
  --data-urlencode "message=Your OTP is 482913. Do not share it." \
  --data-urlencode "format=json"
```
</details>

The text must match one of your DLT-approved templates for that sender ID, or operators will not deliver it.

## Integrations

**SpringEdge Messaging** add-ons are free and send SMS and WhatsApp messages from the software you already run. They read your own sender IDs and approved templates from your account, so every message matches DLT.

| Software | What it sends | Get it |
|---|---|---|
| **WooCommerce** | Order SMS, admin alerts, COD order verification by OTP, WhatsApp | [WordPress.org](https://wordpress.org/plugins/springedge-sms/) · [source](https://github.com/spring-edge/springedge-woocommerce) |
| **Chrome** | DLT SMS and WhatsApp templates from the browser, bulk CSV sends, delivery status | [Chrome Web Store](https://chromewebstore.google.com/detail/kkocbflcbijpdgophmbopianlpbcfhbh) · [source](https://github.com/spring-edge/springedge-chrome-extension) |
| **n8n** | SMS and WhatsApp steps in any n8n workflow | [npm](https://www.npmjs.com/package/n8n-nodes-springedge) · [source](https://github.com/spring-edge/n8n-nodes-springedge) |
| **TallyPrime and BUSY** | Invoices, receipts and payment reminders by SMS or WhatsApp (Windows) | [Download](https://github.com/spring-edge/springedge-tally-busy/releases/latest) · [source](https://github.com/spring-edge/springedge-tally-busy) |
| **PrestaShop 8 and 9** | Order-status SMS and WhatsApp, new-order alerts, welcome messages | [Download](https://github.com/spring-edge/springedge-prestashop/releases/latest) · [source](https://github.com/spring-edge/springedge-prestashop) |
| **ERPNext** (v15, v16) | ERPNext's own SMS through SpringEdge with real errors and delivery status, WhatsApp via frappe_whatsapp | [Install](https://github.com/spring-edge/springedge-erpnext#installation) · [source](https://github.com/spring-edge/springedge-erpnext) |
| **Vtiger CRM** | SMS from records, lists and workflows, delivery status, a WhatsApp workflow module | [Download](https://github.com/spring-edge/springedge-vtiger/releases) · [source](https://github.com/spring-edge/springedge-vtiger) |

## How we build these

- **Tested on every change.** Each repository runs its test suite in GitHub Actions across the language and platform versions it supports. CI never sends a real message: tests use a mock SpringEdge API or no network at all.
- **Your API key stays yours.** The SDKs send it only over HTTPS to SpringEdge, never in a URL, and keep it out of error messages and logs.
- **The source is what ships.** Release files match what is published on WordPress.org and the Chrome Web Store.

## Support

- Questions and accounts: [springedge.com](https://www.springedge.com) or **contact@springedge.com**
- Bugs and feature requests: open an issue in the repository concerned
- Security problems: please email contact@springedge.com instead of opening a public issue (each repository's SECURITY.md has details)
