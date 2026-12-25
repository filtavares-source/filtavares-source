# Reliable transaction ingestion with n8n

**Case study · Finance operations · API integration**

## Context

A scheduled financial integration needed to retrieve transaction records reliably. During testing, a workflow requested a new authentication token for every date window. Repeated authentication requests triggered the API's rate limit, even though the transaction endpoint itself was accepting requests.

## My contribution

I changed the workflow to separate authentication from data retrieval. Instead of repeatedly authenticating inside a loop of date windows, the revised design requests one token per run, then retrieves the required records using cursor-based pagination.

## Design

```mermaid
flowchart LR
  A[Scheduled run] --> B[Authenticate once]
  B --> C[Request transaction page]
  C --> D[Collect records]
  D --> E{More pages?}
  E -->|Yes| C
  E -->|No| F[Pass records to financial workflow]
```

At the configured interval of 15 minutes, one normal authentication per execution means four authentication requests per hour by design. This is a design calculation, not a measured production-performance improvement.

## Synthetic example

The following illustrates the pagination mechanism without using real business records, URLs, or credentials.

| Call | Mock response | Next cursor |
| --- | --- | --- |
| Authentication | One temporary test token | — |
| Page 1 | DEMO-01, DEMO-02 | p2 |
| Page 2 | DEMO-03 | None |

Expected result: one normal authentication call, two page calls, and three records collected. The example illustrates the design; it does not reproduce a live workflow.

## Trade-offs and next steps

- Cursor pagination removes the need to repeatedly split the query into fixed date windows, but the workflow still needs a clear stopping condition.
- Authentication frequency is independent of the number of transaction pages. Token expiration and rejected requests still need explicit handling.
- A production-hardening extension would add controlled retries, idempotency, structured logs, and a checkpoint strategy. These are proposed improvements, not claims about the current deployment.
- Measure actual request counts, completion rates, and duplicate or missing records before quantifying production benefits.

## Takeaway

An integration can fail even when its business-data endpoint works. Separating authentication, retrieval, and validation makes resource limits visible and creates a more maintainable design.

**Relevant tools:** n8n, REST APIs, scheduled workflows, cursor-based pagination.
