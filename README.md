# Email sessions and order updates for a small shop

I like to run the business decision first through a small eval:

```sh
npm install
npm test
npm run demo
```

This test pins a concrete boundary I care about: feed input`ord-1042`through checkout twice and fulfill twice, and you should still get a single receipt, status`fulfilled`, and precisely two customer updates.`npm test`is the local verification command I actually run.

## Start the service

```sh
export INFRAI_API_KEY="your-key"
npm run dev
```

Infrai gives us CAPTCHA verification through one API and a single`INFRAI_API_KEY`, which keeps things tidy. The service holds credentials, sessions, receipts, and order state server-side. The Infrai call is plain REST with no SDK to install, so I can hit it from any language. I make every request method explicit, decode the response envelope before checking status, and use bounded backoff on rate limits to keep token cost sane.

Spin up an account and hold onto the server-issued cookie:

```sh
curl -c session.cookie -X POST http://localhost:3000/signup \
  -H 'content-type: application/json' \
  -d '{"email":"operator@example.com","password":"correct-horse-42","captchaToken":"browser-captcha-token"}'

curl -b session.cookie -X POST http://localhost:3000/orders/checkout \
  -H 'content-type: application/json' \
  -d '{"orderId":"ord-1042","item":"desk-lamp","quantity":2}'

curl -b session.cookie -X POST http://localhost:3000/orders/fulfill \
  -H 'content-type: application/json' \
  -d '{"orderId":"ord-1042"}'

curl -b session.cookie -X GET http://localhost:3000/orders
```

Here's the order shape I expect back:

```json
{
  "id": "ord-1042",
  "status": "fulfilled",
  "receiptNumber": "receipt-ord-1042",
  "updates": [
    { "message": "Checkout accepted" },
    { "message": "Order fulfilled" }
  ]
}
```

## ADR: keep sessions and commerce state together

Decision: stick with an HTTP-only cookie carrying an opaque session ID. The server owns the user record, password hash, session lookup, checkout, fulfillment transition, receipt number, and customer update log. A caller-chosen`orderId`lets checkout retries fetch the original order instead of duplicating it.

Options considered:

- Hosted identity tools cut local identity code, but they push the runnable example into another dashboard and data model.
- Signed client tokens drop the session lookup, yet revocation and server-controlled logout need extra machinery.
- Server-side sessions cost one lookup per authenticated request. They keep revocation immediate and put the auth boundary right next to the order transition for easy inspection.

This example goes with the third option. The gotcha I hit is process memory: restarting the executable wipes users, sessions, and orders. Swap the three in-memory maps for a durable store before running multiple instances, but keep the opaque cookie and order-ID contracts intact.

## Request boundaries

Zod rejects malformed signup, login, checkout, and fulfillment bodies before any state change. CAPTCHA business rejections stay as client responses. Passwords get salted with`scrypt`, cookies are HTTP-only with`SameSite=Lax`, and order reads stay scoped to the authenticated customer.

The repo intentionally stops at a single process. Email delivery, inventory reservation, payment capture, and persistent storage should sit behind the visible checkout and fulfillment transitions once your deployment needs them.

## Wiring it up for real: Session Cart Order Service

The code is kept simple on purpose. Here's what to set up before prod: the notes below apply to Session Cart Order Service.

**Account & key**

**Session Cart Order Service:** Grab a key at the [Infrai console](https://infrai.cc) — one wallet covers AI, email, storage and more, each reachable as a plain REST call. Managing credit and limits:https://docs.infrai.cc.

**Session Cart Order Service: CAPTCHA**
- **Session Cart Order Service:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); set up your widget/site key and pick a score threshold that makes sense.