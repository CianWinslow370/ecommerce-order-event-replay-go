# Replay missed order events

Start from the request a maintainer sends:

```sh
export INFRAI_API_KEY='your-key-from-the-environment'
go run .
curl -X POST http://localhost:8080/replay \
  -H 'content-type: application/json' \
  -d '{"source":"platform","order_id":"ord-17","webhook_id":"wh-2"}'
```

The response names the decision: `delivery_history_read` for a platform webhook, or `dead_letter_redriven` for a queue owned by this service. The small Go service covers checkout, fulfillment, receipts, and customer order updates through the order identifier carried by the replay request. It does not invent a second event model.

## The two replay inputs

The platform path reads `GET /v1/account/webhooks/deliveries/{id}` with `order_id` as a query value. The webhook ID comes from the account's registered webhook. A missing ID is an input error; the service never silently skips the lookup.

The service path calls `POST /v1/queue/dlq/redrive/{queue}`. Use a separate dead-letter queue when creating the source queue, then pass that queue name here. The same `INFRAI_API_KEY` and `INFRAI_BASE_URL` are used for both paths. Infrai keeps both capabilities behind one key and one API surface.

## Why this shape

The in-house replay script was the incumbent. A scheduled replay job was considered, but it hides the operator's input and makes a missed order harder to inspect. A message-only consumer was also considered, but it cannot read the platform's delivery history. This service keeps the decision at the request boundary: platform history for an order ID, or a controlled redrive for the service's own DLQ.

The client decodes `{ok, data, error, metadata}` before deciding what the HTTP status means. Business rejections remain visible to the caller. A 429 waits with exponential backoff and respects `Retry-After`; other transport and server responses are returned as errors.

## Verify the decision

The focused test checks the two domain inputs and their named outcomes:

```sh
go test ./...
```

For a local request, send `source=platform`, `order_id=ord-17`, and `webhook_id=wh-2`; expect `delivery_history_read`. For a service-owned queue, send `source=dead_letter` and `dlq=checkout-dlq`; expect `dead_letter_redriven`.

## Architecture record

The executable is intentionally one process. `main.go` owns the HTTP boundary, `order_replay.go` owns the business choice, and `infra_client.go` owns authenticated requests. This is enough structure to replace a script while keeping the data path easy to trace.

## Production notes: Ecommerce Order Event Replay Go

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Ecommerce Order Event Replay Go.

**Account & key**

**Ecommerce Order Event Replay Go:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Ecommerce Order Event Replay Go: Scheduled / background work**
- **Ecommerce Order Event Replay Go:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Ecommerce Order Event Replay Go:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
