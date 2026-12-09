# fal repository hardening

Reviewed public main at `94033188fb48aa806976a1fca65489ea63b473cb`
and the published `v0.1.1` package on 2026-11-26. Scope covered the native
client, request and response contracts, authentication, package exports,
release gate, examples, and documentation.

- **Queue routing.** Submit sends the complete model endpoint. Status,
  result, and cancel use the owner and app. GET and PUT omit a body.
  The result retains the provider's JSON media schema and output URLs.
  [Submit](https://fal.ai/docs/api-reference/inference-api/queue/submit-path),
  [status](https://fal.ai/docs/api-reference/inference-api/queue/status),
  [result](https://fal.ai/docs/api-reference/inference-api/queue/result),
  [cancel](https://fal.ai/docs/api-reference/inference-api/queue/cancel).
- **Request validation.** Each request validates the base URL, identifiers,
  timeout, and credential header before dispatch. HTTPS redirects are
  disabled. An empty key omits authorization.
- **Response handling.** Submit requires a usable request ID. Cancel accepts
  an empty successful response. Malformed statuses and JSON return a
  structured error, and structured provider rejection details retain their
  shape with configured credential values suppressed.
- **Runtime and packaging.** Kujo 1.3.0 is the first published runtime with
  synchronous HTTP redirect control. The custom-transport consumer passed
  with the 1.3.0 interpreter. Baseline and candidate both failed in its
  default engine with an injected Result callback. The candidate passed
  both engines in the checksum-verified Kujo 1.10.0 release.
  [Kujo 1.3.0 HTTP implementation](https://github.com/kujolang/kujo/blob/v1.3.0/src/interpreter/native_functions/http.rs#L62).

Three existing offline tests passed at baseline. Four added fixture contracts
failed against the baseline and all seven passed on released 1.3.0 and 1.10.0.
A clean Git archive exercised all five public exports and gave identical
1.10.0 default and interpreter output. Kennel installed the published
`v0.1.1` tag in a fresh project, repeated install from the lockfile,
validated the manifest, and passed the installed export smoke test.

Each queue operation makes one call to the supplied transport. The repository
has no polling loop, persistence, asynchronous workers, SDK dependencies,
or hosted CI workflow. Verification used deterministic local fixtures
without provider credentials or paid requests.

## Transport result follow-up, December 9, 2026

On `main` at `c880fa1`, a native transport that returned a dictionary instead of a Result fell through to no usable failure response. The request boundary now returns a structured error explicitly. The source review also checked queue submit and lifecycle paths, injected transport, JSON and credentials, tests, and package exports. The package has no persistent state, poller, MCP tools, model prompts, or dependency beyond the runtime. The caller controls polling and holds the returned output references. No performance change is claimed.

The new queue status fixture failed with an invalid index operation on the baseline. All eight offline tests and the source consumer smoke passed on Kujo 1.10.0 after the fix. `git diff --check` passed. Verification used local fixtures.
