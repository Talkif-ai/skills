---
name: transfer-calls
description: Hand a live Talkif call from the AI to a person or to your own server — transfer destinations (phone, people in the dashboard, your app) and destination groups by API, member tags, hours and availability for team routing, and receiving transfer offers in your app (signed webhook, accept or decline, join the audio). Use when a flow must pass calls to humans or another system.
---

# Transfer calls

## Concepts

A transfer has two halves. **When** to transfer is the AI's decision, described on a flow's **Transfer** node (warm or cold, plus the handoff case fields the AI collects). **Where** the call goes is never the AI's choice: it is a **destination** or a **destination group** you create in advance. If nobody answers, the agent is told and keeps talking with the caller.

| Destination `kind` | `config` | Rings |
|---|---|---|
| `phone` | `{ "number": "+E164", "callerId": "did" \| "caller", "fromNumberId"?: "<your number id>" }` | an outside number; `did` shows the number the caller dialled (recommended) |
| `available_humans` | `{ "userIds": null }` (everyone available) or `{ "userIds": ["<user id>", …] }`, optional `"tags": ["sales"]` | teammates who can take calls in the dashboard right now, within their hours |
| `app` | `{ "url": "https://…" }` | your server, through a signed `transfer.offer` webhook |

A **group** rings 1–10 destinations at once (`simultaneous`); the first to answer gets the call. Point flows at groups, so changing who picks up needs no republish. A destination or group used by a published flow can't be deleted (`409 in_use`, `meta.flows` / `meta.groups` name the users).

Scopes: `transfers` (read to list, write to change) for destinations, groups, tags, hours and availability; `transfer_offers:read` / `transfer_offers:write` for the server that accepts offers. Keep the two on different keys.

## Destinations and groups

`POST /api/v1/transfers/destinations`, then `POST /api/v1/transfers/destination-groups`:

```json
{ "name": "Billing desk", "kind": "phone", "config": { "number": "+905321234567", "callerId": "did" } }
```
```json
{ "name": "Support", "members": [{ "destinationId": "<id>", "ringTimeoutSecs": 20 }], "totalTimeoutSecs": 30 }
```

```typescript
const desk = await client.transfers.createDestination({
  name: "Billing desk", kind: "phone", config: { number: "+905321234567", callerId: "did" },
});
const group = await client.transfers.createGroup({
  name: "Support", members: [{ destinationId: desk.id, ringTimeoutSecs: 20 }], totalTimeoutSecs: 30,
});
```
```python
desk = client.transfers.create_destination(
    name="Billing desk", kind="phone", config={"number": "+905321234567", "callerId": "did"})
from talkif import DestinationGroupMember

group = client.transfers.create_group(
    name="Support", members=[DestinationGroupMember(destination_id=desk.id, ring_timeout_secs=20)],
    total_timeout_secs=30)
```

`PUT /transfers/destinations/{id}`: the kind can't change, and `config` replaces the whole object. `PUT /transfers/destination-groups/{id}`: `members` replaces the whole list. Limits: `ringTimeoutSecs` 5–45, `totalTimeoutSecs` 5–60 (default 30), names unique per account (1–100 characters), at most 10 `app` destinations per account. Emergency, special-service and premium-rate numbers are refused.

## Teams: tags, hours, availability

In a team account an `available_humans` destination with `tags` rings only members who carry one of the tags, are within their hours and are available. If nobody matches, nobody rings and the transfer fails as unanswered; it never falls back to everyone. Tags and hours belong to the organization, so they apply in every account it owns. On a personal account the lists are empty.

- `GET /transfers/members`: user ID, name, role, tags, hours and availability per member (the user ID is what `userIds` takes). `GET /transfers/member-tags`: tags in use, with counts.
- `PUT /transfers/members/{memberId}/tags` `{ "tags": ["sales", "billing"] }`: replaces the list (lowercased, spaces become `-`, at most 20 tags of 32 characters). Owner or admin only.
- `PUT` / `DELETE /transfers/members/{memberId}/hours`: weekly ranges in the member's time zone; a range never crosses midnight. The member, or an owner or admin.
- `PUT /transfers/members/{memberId}/availability` `{ "status": "away", "until": "<RFC 3339, at most 30 days ahead>" }`: `available`, `away` or `offline`. An owner or admin can set someone away or offline, and back to available only if the member didn't turn calls off themselves.
- `GET /transfers/members/stats?period=today|7d|30d`: per person, how often a transfer rang them, answered, declined or missed, and the median time to answer.

## Receive offers in your app

1. Create an `app` destination. The create response carries `signingSecret` **once**: store it.
2. Each transfer `POST`s `transfer.offer` to your URL with `Talkif-Signature: t=<unix>,v1=<hex>`. `v1` is HMAC-SHA256 of `"<t>.<raw body>"` with the secret; accept if any `v1` matches (two during a rotation), reject a `t` older than 5 minutes, de-duplicate on `Talkif-Delivery-Id`. The same scheme as the `verify-webhooks` skill.
3. **Reply `2xx` within 3 seconds**; anything else counts as a decline. Offers are not retried.
4. Accept before `acceptUntil`: `POST /transfers/offers/{offerId}/accept`. Without a body the reply has `joinUrl` + `joinToken` (a WebSocket, 16 kHz 16-bit mono PCM, 640-byte binary frames both ways); with `{ "sdpOffer": "<SDP>" }` it has `sdpAnswer` + `iceServers` (WebRTC). Join within 10 s (20 s for WebRTC) or the offer counts as unanswered.

```typescript
const join = await client.transfers.acceptOffer({ offerId, body: {} });           // WebSocket join
await client.transfers.declineOffer({ offerId });                                 // let it move on
```
```python
join = client.transfers.accept_offer(offer_id)
client.transfers.decline_offer(offer_id)
```

The first accept wins: later ones get `409 offer_taken`, late ones `409 offer_expired`. Retrying an accept with the same key returns a fresh join. An offer that ends unanswered sends a best-effort `transfer.offer.withdrawn` (`answered_elsewhere`, `cancelled`, `expired`). `POST /transfers/destinations/{id}/test` sends a signed sample offer (`"test": true`, can't be accepted; 5 per destination per minute); `GET /transfers/destinations/{id}/deliveries` shows the last 20; `POST /transfers/destinations/{id}/rotate-secret` keeps the old secret valid for 24 hours.

## Gotchas

- A call can be offered to people at most twice; a later transfer to people fails straight away and the agent carries on.
- If your person hangs up within 15 seconds of being connected, the agent comes back to the caller.
- Tell each transferring agent's prompt what to offer when nobody answers: a callback or taking a message.

Docs: https://docs.talkif.ai/build/transfer-calls-to-people · https://docs.talkif.ai/build/receive-transfers-in-your-app
