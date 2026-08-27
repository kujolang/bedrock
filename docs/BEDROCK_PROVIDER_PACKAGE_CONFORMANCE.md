# AWS Bedrock Provider Package Contract v1 Conformance

Contract version: `1.0.1`.

| Requirement | Result | Evidence |
|---|---|---|
| README/license/source/tests | PASS | Required artifacts and onboarding README. |
| Native client/fidelity | PASS | Converse/InvokeModel and region/model fields preserved. |
| AI SDK adapter | N/A | Safe generic signing primitive is not available in package scope. |
| Authentication/security | PASS | Regional host, HTTPS, redaction, and credential checks. |
| Deterministic tests | PASS | Three offline fixture tests. |
| Kennel manifest/exports | PASS | Valid manifest and explicit exports. |
| Clean-room distribution | PASS | Fresh v0.1.1 install, reinstall, validation, and installed smoke. |
| Release metadata | PASS | Immutable v0.1.1 tag and verified remote commit. |
| Documentation/agent guidance | PASS | README, report, conformance, example, AGENTS. |

Applicable native Contract v1 requirements pass; AI SDK integration is N/A by
design and not falsely advertised.
