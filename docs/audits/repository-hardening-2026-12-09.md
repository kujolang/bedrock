# bedrock repository hardening

Reviewed `main` at `9bd7545b31cb5720c623251dac4c4c7f2f0ac6d7`. Verified code commit is `6b3f051f5aa94108804a8aefd7774fe5176309a5`. This Kujo package provides regional Converse and InvokeModel. Tests use Kujo 1.10.0 and deterministic injected transport. Where the provider release script runs driver tests, they resolve imports from the AI SDK source at `f3126dded28102f40d0ddecd50a559105c66f905`.

| ID | Priority | Area | Finding and evidence | Status |
| --- | --- | --- | --- | --- |
| HTTP-01 | P2 | Native transport and failure semantics | `src/bedrock.kujo` did not reject every invalid HTTP status before treating the value as a provider response. Injected fixtures failed the new assertion on the audit base. The native boundary now rejects values outside the integer range 100–599 through its existing error shapes. | Fixed |

The release script covers native request construction and response decoding. The source review for this finding traced public exports, the injected and default transport boundaries, and valid HTTP error handling. This package does not own agent context, persistence, queues, or concurrency. The change adds no I/O, dependencies, or public options. Legitimate HTTP statuses, wire payloads, request authentication, exports, and formats are preserved. Performance was not benchmarked for this error-path correction. No downstream change or live service verification was required.

| Command | Before | After |
| --- | --- | --- |
| `KUJO_MODULE_PATH=<AI SDK checkout> bash scripts/release_quality_gate.sh` | 8 tests passed | 9 tests passed |
| `kujo test-run -v tests/native_tests.kujo` with regression added | New assertion failed | Passed as part of release gate |
| `git diff --check` | Clean checkout | Passed |

## Transport result follow-up

Reviewed `main` at `0742491f5306eec7a4b278060a5222b29cc081ea` and verified `1edd1546514a9a1e0f9d4a3c67291057dc0741c9`. An injected transport that returned a plain dictionary fell through the existing Result match and returned no usable response. A type check at the transport boundary now returns the standard `ok: false` response with a diagnostic. Existing transport, HTTP status and data behavior passed the same test gate.

The follow-up reviewed the public exports, regional and FIPS endpoints, signed request headers, model selection and encoding, Converse and InvokeModel payloads, and error diagnostics, fixtures, examples, and package manifest. The package has no third-party dependencies, background work, persistent state, MCP schema, or local prompt assembly. The runtime owns buffering and the network timeout. No performance improvement is claimed.

On Kujo 1.10.0, the 9 baseline tests passed, and the new non-Result regression failed with an invalid index operation. The offline gate passed 10 tests after the change. The source consumer smoke and `git diff --check` also passed. Live provider and published tag verification are outside this follow-up.
