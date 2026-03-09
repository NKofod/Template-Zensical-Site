---
icon: lucide/globe
---

# Endpoints

Detailed documentation for all available API endpoints.

## Items

### List All Items

```
GET /items
```

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | `1` | Page number |
| `per_page` | integer | `20` | Items per page (max 100) |
| `sort` | string | `created_at` | Sort field |
| `order` | string | `desc` | Sort order (`asc` or `desc`) |

**Response:**

```json
{
  "data": [
    {
      "id": "item_abc123",
      "name": "Example Item",
      "description": "A sample item for demonstration",
      "status": "active",
      "created_at": "2026-01-15T10:30:00Z",
      "updated_at": "2026-02-01T14:22:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 42,
    "total_pages": 3
  }
}
```

---

### Get Item by ID

```
GET /items/{id}
```

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | string | The unique item identifier |

**Response:**

```json
{
  "id": "item_abc123",
  "name": "Example Item",
  "description": "A sample item for demonstration",
  "status": "active",
  "tags": ["sample", "demo"],
  "metadata": {
    "version": 3,
    "author": "admin"
  },
  "created_at": "2026-01-15T10:30:00Z",
  "updated_at": "2026-02-01T14:22:00Z"
}
```

---

### Create Item

```
POST /items
```

**Request Body:**

```json
{
  "name": "New Item",
  "description": "Description of the new item",
  "tags": ["example"],
  "metadata": {}
}
```

**Response:** `201 Created`

```json
{
  "id": "item_def456",
  "name": "New Item",
  "description": "Description of the new item",
  "status": "active",
  "tags": ["example"],
  "metadata": {},
  "created_at": "2026-03-09T12:00:00Z",
  "updated_at": "2026-03-09T12:00:00Z"
}
```

---

### Update Item

```
PUT /items/{id}
```

**Request Body:**

```json
{
  "name": "Updated Item Name",
  "description": "Updated description"
}
```

**Response:** `200 OK`

---

### Delete Item

```
DELETE /items/{id}
```

**Response:** `204 No Content`

## Error Responses

All endpoints return errors in this format:

```json
{
  "error": {
    "code": "not_found",
    "message": "The requested item was not found.",
    "status": 404
  }
}
```

| Status Code | Description |
|-------------|-------------|
| `400` | Bad Request — Invalid input |
| `401` | Unauthorized — Missing or invalid API key |
| `403` | Forbidden — Insufficient permissions |
| `404` | Not Found — Resource does not exist |
| `429` | Too Many Requests — Rate limit exceeded |
| `500` | Internal Server Error |
