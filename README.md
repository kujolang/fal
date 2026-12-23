# fal.ai Provider for Kujo

[![Version](https://img.shields.io/badge/version-0.2.0-black)](https://github.com/kujolang/fal/releases/tag/v0.2.0)
[![License](https://img.shields.io/badge/license-MIT-black)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-black)](https://github.com/kujolang/kujo)

Native fal.ai queue and media inference client for Kujo. Submit, inspect, and
cancel image, video, audio, and other model requests without flattening them to
chat.

## Install

Verified offline with Kujo 1.11.0 and Kennel 1.2.1.

The current branch requires Kujo 1.3.0 or later for HTTP redirect control.
On Kujo 1.3.0 through 1.8.1, use `kujo run consumer.kujo --interpreter` for
applications supplying a custom transport. The default engine was verified
with Kujo 1.10.0.

```bash
kennel add github:kujolang/fal@v0.2.0
kennel install
```

## 30-second quick start

```kujo
from fal import create_client, submit

client := create_client({
    "key": env("FAL_KEY"),
    "model": "fal-ai/flux/schnell",
})

request := submit(client, {
    "input": {"prompt": "A monochrome Kujo mascot"},
})

print(request["data"]["request_id"])
```

## Native Provider API

fal.ai is a queued media inference platform. The native API exposes submit,
status, result, and cancel paths with model schemas and output references.
Submit uses the complete model endpoint. Status, result, and cancel use the
model owner and app followed by the request ID.

```kujo
from fal import create_client, submit, status, result, cancel

client := create_client({"key": env("FAL_KEY")})
created := submit(client, {
    "model": "fal-ai/flux/schnell",
    "input": {"prompt": "A clean developer tool icon"},
})

request_id := created["data"]["request_id"]
progress := status(client, "fal-ai/flux/schnell", request_id)
output := result(client, "fal-ai/flux/schnell", request_id)
cancelled := cancel(client, "fal-ai/flux/schnell", request_id)
```

## AI SDK integration

Queued media generation has no stable AI SDK chat semantic, so this release is
native-only. A future text operation will be added only when the mapping is
explicit and useful.

## Authentication and security

Set `FAL_KEY` for authenticated endpoints. An empty key sends a request
without an authorization header. Requests use HTTPS and disable redirects.
Provider-returned output URLs are preserved as data for the caller.

## Testing and docs

```bash
bash scripts/release_quality_gate.sh
```

See [`docs/`](docs/) for evidence and limitations.
