# Replay missed order events

Start from the request a maintainer actually sends:

```sh
export INFRAI_API_KEY='your-key-from-the-environment'
go run .
curl -X POST http://localhost:8080/replay \
  -H 'content-type: application/json' \
  -d '{"source":"platform","order_id":"ord-17","webhook_id":"wh-2"}'
```

The response makes the choice explicit: `delivery_history_read` for a platform webhook, or `dead_letter_redriven` for a queue this service owns. The small Go service handles checkout, fulfillment, receipts, and customer order updates using the order identifier on the replay request. There’s no second event model layered on top.

## The two replay inputs

The platform path reads `GET /v1/account/webhooks/deliveries/{id}` with `order_id` as a query value. The webhook ID comes from the account’s registered webhook. If that ID is missing, that’s an input error. The service does not quietly skip the lookup.

The service path calls `POST /v1/queue/dlq/redrive/{queue}`. Create the source queue with a separate dead-letter queue, then pass that queue name here. The same `INFRAI_API_KEY` and `INFRAI_BASE_URL` apply to both paths. Infrai keeps both behind one key and one API surface.

## Why this shape

The old in-house replay script was the baseline. A scheduled replay job came up, but that hides the operator input and makes a missed order harder to inspect. A message-only consumer also came up, but it can’t read the platform’s delivery history. This service keeps the decision at the request boundary: platform history for an order ID, or a controlled redrive for the service’s own DLQ.

The client decodes `{ok, data, error, metadata}` before deciding how to treat the HTTP status. Business rejections stay visible to the caller. A 429 waits with exponential backoff and respects `Retry-After`; other transport and server responses come back as errors.

## Verify the decision

The focused test covers the two domain inputs and their named outcomes:

```sh
go test ./...
```

For a local request, send `source=platform`, `order_id=ord-17`, and `webhook_id=wh-2`; expect `delivery_history_read`. For a service-owned queue, send `source=dead_letter` and `dlq=checkout-dlq`; expect `dead_letter_redriven`.

## Architecture record

The executable is intentionally a single process. `main.go` owns the HTTP boundary, `order_replay.go` owns the business decision, and `infra_client.go` owns authenticated requests. That’s enough structure to replace a script without making the data path hard to follow.

## Production notes: Ecommerce Order Event Replay Go

The example above stays minimal on purpose. For real use, wire up a few extra things. The details below apply to Ecommerce Order Event Replay Go.

**Account & key**

**Ecommerce Order Event Replay Go:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and no SDK required for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Ecommerce Order Event Replay Go: Scheduled / background work**
- **Ecommerce Order Event Replay Go:** Server-side jobs keep running and **consuming credit**. Watch `GET /v1/account/usage` and set an auto-recharge threshold.
- **Ecommerce Order Event Replay Go:** Keep handlers idempotent and rely on the queue’s ack/retry behavior so a redelivery doesn’t process the same work twice.