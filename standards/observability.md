# Standard: Observability

If you can't see what production is doing, you can't fix it when it breaks. Agents can write code; they can't read production they don't have eyes into.

---

## The minimum bar

Every production system meets these three:

1. **Every error path emits a structured log.** With request ID, user ID (if applicable), and the actual error.
2. **Every endpoint has a latency metric.** P50, P95, P99 — visible in a dashboard, not just in CloudWatch.
3. **Every cron / scheduled job has a heartbeat.** If it didn't run, you find out within an hour, not next week.

If any of those three are missing, the system is undermonitored regardless of how many other dashboards exist.

---

## What to log (and what not to)

### Log these
- **Errors** — with stack traces and the input that caused them
- **State transitions** — order created, user signed up, payment processed
- **External calls** — every API call out, with duration and response status
- **Auth events** — login, logout, permission changes
- **Anything irreversible** — deletes, payments, emails sent

### Don't log these
- **Happy-path verbosity** — `Entered function X`, `Loop iteration 47`
- **Anything secret** — passwords, API keys, tokens, full credit card numbers
- **PII unless required** — and if required, mark it explicitly so log retention can scrub it
- **Debug noise** — turn it off in production

The rule: logs should let you reconstruct what happened. They shouldn't be a stream of consciousness.

---

## Structured logs, not strings

```
// bad
console.log(`Order ${orderId} processed for user ${userId}`)

// good
log.info('order.processed', { order_id: orderId, user_id: userId })
```

Structured logs are queryable. String logs are grepable. Queryable wins at scale.

Use one logger across the app. Set the schema:
- `event` — short snake-case event name (`order.processed`)
- `level` — `info | warn | error`
- `timestamp` — ISO 8601
- `request_id` — UUID per request, propagated across services
- Domain fields — `order_id`, `user_id`, etc.

---

## Metrics

The four metric types and when to use each:

| Type | Use for | Example |
|---|---|---|
| **Counter** | Things that go up (events) | `orders.created`, `errors.total` |
| **Gauge** | Things that go up and down (state) | `active.connections`, `queue.depth` |
| **Histogram** | Latency, sizes, distributions | `request.duration_ms`, `payload.bytes` |
| **Summary** | Like histogram, but with quantiles | `request.duration.p99` |

**The big four metrics every service should expose:**
1. **Request rate** (requests/sec)
2. **Error rate** (% of requests that 5xx'd)
3. **Latency** (P50, P95, P99)
4. **Saturation** (CPU, memory, queue depth)

These four answer "is the system healthy?" without needing a custom dashboard.

---

## Tracing

For request flows that cross services:
- Generate a request ID at the entry point
- Propagate it through every downstream call (header, log field, context)
- Log it on every event tied to that request

You don't need OpenTelemetry on day one. You do need request IDs from day one.

---

## Alerting

**Alert on symptoms, not causes.**

- **Bad:** "CPU on host-3 is at 95%" (cause; might be fine)
- **Good:** "P99 latency is >2s for 5+ minutes" (symptom; users feel it)

The user doesn't care about your CPU. They care that the page loads.

### Alert volume rule
- An alert that fires more than once a week and isn't actionable is **noise**. Fix or delete.
- An alert that fires and the response is "ack and move on" should be deleted.
- Every active alert should have a written runbook for what to do.

---

## What about cron jobs?

Crons fail silently — they don't have a user complaining. Heartbeat them.

- Every cron pushes a heartbeat after success
- A monitor checks the heartbeat freshness
- If the heartbeat is older than 1.5x the expected interval, alert

This is non-negotiable. I have shipped crons without heartbeats and learned about the failure from a stakeholder asking why the report didn't show up. Once was enough.

---

## What good looks like (observability PR checklist)

- [ ] New endpoints emit a latency metric
- [ ] New error paths emit a structured log
- [ ] New external calls have request-IDs propagated
- [ ] New crons have heartbeats
- [ ] No new `console.log` / `print()` left in (use the logger)
- [ ] No new alerts that fire >1× per week without action

---

## Why this matters for agent-driven dev

Agents can't see what they can't read. If production breaks and the only signal is "users are complaining," the agent has nothing to debug. With good observability:

- Agent reads the logs, identifies the failing path
- Agent proposes a fix with a regression test
- Human approves the fix and the deploy

Without good observability:

- Agent guesses
- Human investigates manually
- Throughput drops to baseline

**Observability is the substrate that lets agents help in incident response.** Without it, on-call is a human-only activity.
