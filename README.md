# fal.ai Provider for Kujo

[![Version](https://img.shields.io/badge/version-0.1.1-black)](https://github.com/kujolang/fal/releases/tag/v0.1.1)
[![License](https://img.shields.io/badge/license-MIT-black)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-black)](https://github.com/kujolang/kujo)

Native fal.ai queue and media inference client for Kujo. Submit, inspect, and
cancel image, video, audio, and other model requests without flattening them to
chat.

## Install

```bash
kujo kennel add github:kujolang/fal@v0.1.1
kujo kennel install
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

Set `FAL_KEY`. Requests use `https://queue.fal.run`, reject unsafe endpoints,
and redact credentials. Provider-returned output URLs are references and are
not fetched automatically.

## Testing and docs

```bash
bash scripts/release_quality_gate.sh
```

See [`docs/`](docs/) for evidence and limitations.
