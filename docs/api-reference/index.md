---
icon: lucide/book
---

# API Reference

This section provides a sample API reference to demonstrate how technical documentation can be structured using this template.

!!! info "This is a template"
    The API documented here is fictional and serves as a placeholder. Replace it with your own API documentation.

## Overview

The **Template API** provides a RESTful interface for managing resources. It supports standard CRUD operations and uses JSON for request and response bodies.

**Base URL:**

```
https://api.example.com/v1
```

## Quick Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/items` | List all items |
| `GET` | `/items/{id}` | Get a specific item |
| `POST` | `/items` | Create a new item |
| `PUT` | `/items/{id}` | Update an existing item |
| `DELETE` | `/items/{id}` | Delete an item |

## Sections

- **[Endpoints](endpoints.md)** — Detailed endpoint documentation with request/response schemas
- **[Authentication](authentication.md)** — How to authenticate API requests
- **[Examples](examples.md)** — Code examples in multiple languages

## Rate Limits

| Plan | Requests per minute | Requests per day |
|------|-------------------|-----------------|
| Free | 60 | 10,000 |
| Pro | 300 | 100,000 |
| Enterprise | Unlimited | Unlimited |

!!! warning "Rate limiting"
    When you exceed the rate limit, the API returns a `429 Too Many Requests` response. Include a `Retry-After` header check in your client code.
