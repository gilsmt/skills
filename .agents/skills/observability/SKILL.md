---
name: observability
description: Use before implementing observability traces or logs in a medium to large scale production system.
---

<!-- Based on ["Logging sucks. And here's how to make it better."](https://loggingsucks.com/) by Boris Tane, and his [logging-best-practices skill](https://github.com/boristane/agent-skills/tree/main/skills/logging-best-practices). -->

When helping with logging, observability, or debugging strategies, follow these principles:

## Core Philosophy

- Logs are optimized for querying, not writing — always design with debugging in mind
- Prefer one wide event per request per service over many scattered log lines
- Context is everything — a log without correlation IDs is useless in distributed systems
- Logs are for humans during incidents, not just for compliance or "just in case"
- If you can't filter and search your logs effectively, they provide zero value

## Wide Events (Canonical Log Lines)

Emit one context-rich event per request per service. Build it throughout the request lifecycle and emit it once at completion (e.g., in a `finally` block) instead of scattering log lines through the handler.

```typescript
// Bad: scattered lines with no shared context
console.log("checkout started");
console.log("user fetched", user.id);

// Good: middleware owns the event lifecycle and emits exactly once
app.use(async (req, res, next) => {
    const startedAt = Date.now();
    const event: Record<string, unknown> = {
        event: "http_request",
        request_id: req.id,
        method: req.method,
        path: req.path,
        ...envContext, // service, environment, version, region, commit hash, deployment, instance
    };
    res.locals.event = event;

    try {
        await next();
        event.status_code = res.statusCode;
        event.outcome = res.statusCode < 400 ? "success" : "error";
    } catch (error) {
        event.status_code = 500;
        event.outcome = "error";
        event.error = {
            type: (error as Error).name,
            message: (error as Error).message,
        };
        next(error);
    } finally {
        event.duration_ms = Date.now() - startedAt;
        logger.info(event);
    }
});

// Handler: only enrich with business context
app.post("/checkout", async (req, res) => {
    const event = res.locals.event;
    const user = res.locals.user; // set by auth middleware
    const cart = await getCart(user.id);

    event.user = { id: user.id, plan: user.plan };
    event.cart = { total_cents: cart.total };
    event.payment = await charge(cart);
    res.status(200).json({ ok: true });
});
```

- Middleware owns the event lifecycle and emission; handlers only add business context
- Use one logger configured at startup
- Include deployment and runtime context in every event so incidents correlate with releases:
    - commit hash, service version, deployment ID
    - region, availability zone, instance ID
    - environment and stage

```json
{
    "timestamp": "2025-01-15T10:23:45.612Z",
    "level": "info",
    "event": "checkout_completed",
    "request_id": "req_8bf7ec2d",
    "trace_id": "abc123",
    "service": "checkout-service",
    "environment": "prod",
    "method": "POST",
    "path": "/api/checkout",
    "status_code": 200,
    "duration_ms": 1247,
    "user_ref": "usr_7k2",
    "cart": { "item_count": 3, "total_cents": 15999 },
    "payment": { "provider": "stripe", "latency_ms": 1089, "attempt": 1 }
}
```

OpenTelemetry standardizes collection and export, but it does not decide what to log or add business context. Deliberately instrument your wide events; OTel is a delivery mechanism, not a substitute for context.

## Structured Logging Requirements

- Always use key-value pairs (JSON) instead of string interpolation
- Bad: "Payment failed for user 123"
- Good (with an approved pseudonymous identifier): {"event": "payment_failed", "user_ref": "usr_7k2", "reason": "insufficient_funds", "amount": 99.99}
- Structured logs are machine-parseable, enabling aggregation, alerting, and dashboards
- Never log unstructured strings

## Required Fields for Every Log Event

- timestamp — ISO 8601 with timezone (e.g., 2025-01-24T20:00:00Z)
- level — debug, info, warn, error (be consistent, don't invent new levels)
- event — machine-readable event name (e.g., user_login_success)
- request_id or trace_id — for correlating logs across a single request
- service — which service/application emitted this log
- environment — prod, staging, dev

## High-Cardinality, High-Dimensionality Fields (include when available and permitted)

Cardinality is the number of unique values a field can have; dimensionality is the number of fields per event. High-cardinality fields (user IDs, request IDs) let you query one specific case; high dimensionality (many fields) lets you answer questions you didn't anticipate.

- user_id, org_id, account_id — who is affected
- request_id, trace_id, span_id — for distributed tracing
- order_id, transaction_id, job_id — domain-specific identifiers

These fields make logs queryable during incidents. Include person-linked identifiers such as `user_id`, `org_id`, or `account_id` only when they are needed for a defined operational purpose and permitted by the applicable data-classification and privacy policy. Treat them as potentially personal or sensitive data.

When user-level correlation is needed, prefer an approved, purpose-scoped pseudonymous identifier over direct identifiers such as a name, email address, or phone number. Pseudonymous identifiers remain sensitive and still need appropriate access and retention controls. Omit identifiers when they are not needed or are not approved; use request/trace IDs or aggregate data instead. Never log credentials or raw tokens.

Look for opportunities to include approved high-cardinality fields that can help identify the root cause of an issue quickly.

## Context Propagation

- Pass trace/request IDs through all service boundaries (HTTP headers, message queues, etc.)
- Downstream services must inherit correlation IDs from upstream
- Use middleware or interceptors to automatically inject context into every log
- For async jobs, store and restore the original request context

## Log Levels

- debug — Verbose details for local development, usually disabled in production
- info — Normal operations worth recording (user actions, job completions, deploys)
- warn — Something unexpected happened but the system handled it (retries, fallbacks)
- error — Something failed and likely needs human attention (exceptions, failed requests)

Don't log errors for expected conditions (e.g., user enters wrong password).

## What to Log

- Request completion as a wide event (status, duration, outcome, business context)
- State transitions (order created → paid → shipped)
- External service calls (with latency and response codes)
- Authentication and authorization events
- Background job starts, completions, and failures
- Retry attempts and circuit breaker state changes

## What NOT to Log

- Sensitive data (passwords, tokens, credit card numbers, or PII unless its use is necessary and approved; pseudonymous identifiers still require protection)
- Logs inside tight loops (will generate millions of useless entries)
- Success cases that provide no debugging value
- Redundant information already captured by infrastructure (load balancer logs, etc.)
- Unstructured strings or scattered log lines that could be one wide event

## Sampling

Naive head sampling can drop the one request that explains an outage. Prefer tail sampling: decide after the request completes, based on its outcome.

- Always keep errors (5xx, exceptions, failures)
- Always keep slow requests (above your p99 latency threshold)
- Always keep specific users (VIP customers, internal testing accounts, flagged sessions)
- Randomly sample the rest (e.g., 1–5% of successful, fast requests)

## Naming Conventions

- Be consistent across all services — agree on field names as a team
- Pick one casing per field and stick to it: user_id or userId, never both
- Use past-tense verbs for events: payment_completed, not complete_payment
- Prefix events by domain when helpful: auth.login_failed, billing.invoice_created

## Performance Considerations

- Use tail sampling for high-volume logs in production (see above)
- Avoid logging inside hot paths unless absolutely necessary
- Buffer and batch log writes to reduce I/O overhead
- Consider log levels that can be changed at runtime without redeploying

## During Incidents

- Your logs should answer: Who was affected? What failed? When? Why?
- If you can't answer these within 5 minutes of querying, your logging strategy needs work
- Post-incident: add the logs you wished you had
