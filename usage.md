# Usage

## Quick start

Install the client and call ping:

```js
import { createClient } from "happeo-sec-poc";

const client = createClient({ baseUrl: "https://example.com" });
const res = await client.ping();
console.log(res.message);
```

## Send a request

```js
await client.request({ method: "GET", path: "/api/v1/status" });
```

## Error handling

```js
try {
  await client.ping();
} catch (err) {
  console.error("ping failed", err.message);
}
```

## Configuration

| Option | Default | Description |
| --- | --- | --- |
| baseUrl | none | API base URL |
| timeout | 5000 | Timeout in ms |

See the README for more details.
