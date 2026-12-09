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
