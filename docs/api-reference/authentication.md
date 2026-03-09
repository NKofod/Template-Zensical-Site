---
icon: lucide/lock
---

# Authentication

All API requests require authentication via an API key.

## API Key

Include your API key in the `Authorization` header:

```
Authorization: Bearer your_api_key_here
```

### Obtaining an API Key

1. Sign up at [https://api.example.com](https://api.example.com)
2. Navigate to **Settings** → **API Keys**
3. Click **Generate New Key**
4. Copy and store your key securely

!!! warning "Keep your API key secret"
    Never commit API keys to version control or share them publicly. Use environment variables or a secrets manager.

## Example: Authenticated Request

=== "cURL"

    ```bash
    curl -H "Authorization: Bearer your_api_key_here" \
         https://api.example.com/v1/items
    ```

=== "Python"

    ```python
    import requests

    headers = {
        "Authorization": "Bearer your_api_key_here"
    }
    response = requests.get(
        "https://api.example.com/v1/items",
        headers=headers
    )
    print(response.json())
    ```

=== "JavaScript"

    ```javascript
    const response = await fetch("https://api.example.com/v1/items", {
      headers: {
        "Authorization": "Bearer your_api_key_here"
      }
    });
    const data = await response.json();
    console.log(data);
    ```

## Permissions

API keys can have different permission levels:

| Permission | Description |
|------------|-------------|
| `read` | Read-only access to all resources |
| `write` | Read and write access |
| `admin` | Full access including user management |

## Token Expiration

- API keys are valid for **90 days** by default
- You will receive an email notification 7 days before expiration
- Expired keys return a `401 Unauthorized` response
- Regenerate keys from the settings page

## Rate Limiting by Key

Each API key has its own rate limit counter. Rate limit information is included in response headers:

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1709913600
```
