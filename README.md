# REST API Order Sync

Production-style order synchronization workflow built with **Make**, **Supabase**, **HTTP APIs**, **JSON**, **Routers**, and **Error Handling**.

![REST API Order Sync architecture](architecture-diagram.png)

## Overview

This project simulates a real-world integration where customer orders are synchronized from a source API to a destination API.

The workflow includes:

- Receiving an order through a webhook
- Downloading complete order details
- Validating the payload
- Building the destination JSON
- Sending the order to the destination API
- Marking successful synchronizations
- Logging failed synchronizations
- Automatic retry mechanism for failed orders

---

## Main Scenario

```
Webhook
    │
    ▼
Get Order
    │
    ▼
Parse JSON
    │
    ▼
Router
 ├── Valid Order
 │      │
 │      ▼
 │  Claim Order
 │      │
 │      ▼
 │  Iterator
 │      │
 │      ▼
 │ Build JSON
 │      │
 │      ▼
 │ Send to Destination API
 │      │
 │      ▼
 │ Mark Processed
 │
 └── Duplicate Order
```

---

## Retry Worker

A separate Make scenario periodically checks failed synchronizations stored in Supabase and retries them automatically.

```
Supabase
    │
    ▼
Iterator
    │
    ▼
Webhook
```

---

## Technologies

- Make
- Supabase
- REST API
- HTTP
- JSON
- Webhooks
- Routers
- Iterator
- Array Aggregator
- Error Handling

---

## Skills Demonstrated

- REST API integrations
- JSON processing
- API request construction
- Webhook automation
- Database synchronization
- Retry logic
- Error recovery
- Workflow design
- Automation architecture

## Workflow Screenshots

### Main Workflow

![Main Workflow](rest-api-order-sync-workflow.png)

### Retry Worker

![Retry Worker](retry-worker-workflow.png)
