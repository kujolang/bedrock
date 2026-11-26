# AWS Bedrock hardening, 2026-11-26

Baseline `ea21064`. Reviewed the native client, region and endpoint validation, signed request headers, Converse and InvokeModel object contracts, and installed package exports.

`916c3d3` binds signed requests to the selected region's HTTPS Bedrock endpoint, disables redirects, and supports externally supplied session tokens. Converse resolves the requested model, puts an ARN in one path segment, and preserves native content and guardrail data. InvokeModel sends the documented body envelope as the native payload and preserves textual media responses. Errors redact signed authorization and session values from structured data, and successful Converse replies require a JSON object. [AWS Bedrock endpoint reference](https://docs.aws.amazon.com/general/latest/gr/bedrock.html), [Converse API contract](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html), [InvokeModel API contract](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html)

The three baseline tests passed and five added regressions failed on the original code. All eight passed on checksum-verified published Kujo 1.2.0 and on local 1.10.0. The archived consumer's public exports loaded and its fixture had identical bytes in the 1.2.0 interpreter and 1.10.0 default VM. Requests used injected fixture transports.
