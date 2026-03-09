---
icon: lucide/code
---

# API Examples

Practical code examples for common API operations.

## List Items with Pagination

=== "Python"

    ```python
    import requests

    API_KEY = "your_api_key_here"
    BASE_URL = "https://api.example.com/v1"

    def list_items(page=1, per_page=20):
        response = requests.get(
            f"{BASE_URL}/items",
            headers={"Authorization": f"Bearer {API_KEY}"},
            params={"page": page, "per_page": per_page}
        )
        response.raise_for_status()
        return response.json()

    # Get first page
    result = list_items(page=1)
    for item in result["data"]:
        print(f"{item['id']}: {item['name']}")
    ```

=== "JavaScript"

    ```javascript
    const API_KEY = "your_api_key_here";
    const BASE_URL = "https://api.example.com/v1";

    async function listItems(page = 1, perPage = 20) {
      const url = new URL(`${BASE_URL}/items`);
      url.searchParams.set("page", page);
      url.searchParams.set("per_page", perPage);

      const response = await fetch(url, {
        headers: { "Authorization": `Bearer ${API_KEY}` }
      });
      return response.json();
    }

    // Get first page
    const result = await listItems(1);
    result.data.forEach(item => {
      console.log(`${item.id}: ${item.name}`);
    });
    ```

=== "cURL"

    ```bash
    curl -s \
      -H "Authorization: Bearer your_api_key_here" \
      "https://api.example.com/v1/items?page=1&per_page=20" | jq .
    ```

## Create an Item

=== "Python"

    ```python
    def create_item(name, description, tags=None):
        response = requests.post(
            f"{BASE_URL}/items",
            headers={
                "Authorization": f"Bearer {API_KEY}",
                "Content-Type": "application/json"
            },
            json={
                "name": name,
                "description": description,
                "tags": tags or []
            }
        )
        response.raise_for_status()
        return response.json()

    new_item = create_item(
        "My Project",
        "A sample project created via the API",
        tags=["demo", "api"]
    )
    print(f"Created: {new_item['id']}")
    ```

=== "JavaScript"

    ```javascript
    async function createItem(name, description, tags = []) {
      const response = await fetch(`${BASE_URL}/items`, {
        method: "POST",
        headers: {
          "Authorization": `Bearer ${API_KEY}`,
          "Content-Type": "application/json"
        },
        body: JSON.stringify({ name, description, tags })
      });
      return response.json();
    }

    const newItem = await createItem(
      "My Project",
      "A sample project created via the API",
      ["demo", "api"]
    );
    console.log(`Created: ${newItem.id}`);
    ```

## Error Handling

=== "Python"

    ```python
    import requests

    try:
        response = requests.get(
            f"{BASE_URL}/items/nonexistent",
            headers={"Authorization": f"Bearer {API_KEY}"}
        )
        response.raise_for_status()
    except requests.exceptions.HTTPError as e:
        error = e.response.json()["error"]
        print(f"Error {error['status']}: {error['message']}")
    ```

=== "JavaScript"

    ```javascript
    try {
      const response = await fetch(`${BASE_URL}/items/nonexistent`, {
        headers: { "Authorization": `Bearer ${API_KEY}` }
      });

      if (!response.ok) {
        const { error } = await response.json();
        console.error(`Error ${error.status}: ${error.message}`);
      }
    } catch (err) {
      console.error("Network error:", err.message);
    }
    ```

## Bulk Operations

=== "Python"

    ```python
    import asyncio
    import aiohttp

    async def bulk_create_items(items):
        async with aiohttp.ClientSession() as session:
            tasks = []
            for item in items:
                task = session.post(
                    f"{BASE_URL}/items",
                    headers={
                        "Authorization": f"Bearer {API_KEY}",
                        "Content-Type": "application/json"
                    },
                    json=item
                )
                tasks.append(task)

            responses = await asyncio.gather(*tasks)
            return [await r.json() for r in responses]

    items_to_create = [
        {"name": f"Item {i}", "description": f"Bulk item {i}"}
        for i in range(1, 6)
    ]

    results = asyncio.run(bulk_create_items(items_to_create))
    for result in results:
        print(f"Created: {result['id']}")
    ```

!!! tip "Batch endpoints"
    For large bulk operations, check if the API provides dedicated batch endpoints to reduce the number of HTTP requests.
