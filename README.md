# AWS Bedrock Provider for Kujo

[![Version](https://img.shields.io/badge/version-0.2.0-black)](https://github.com/kujolang/bedrock/releases/tag/v0.2.0)
[![License](https://img.shields.io/badge/license-MIT-black)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-black)](https://github.com/kujolang/kujo)

Native AWS Bedrock runtime client for Kujo. Preserve region, model ID, and
Converse and InvokeModel request semantics. Native redirect protection requires Kujo 1.2.0 or newer.

## Install

Verified offline with Kujo 1.11.0 and Kennel 1.2.1.

```bash
kennel add github:kujolang/bedrock@v0.2.0
kennel install
```

## 30-second quick start

```kujo
from bedrock import create_client, converse

client := create_client({
    "region": "us-east-1",
    "authorization": env("AWS_BEDROCK_AUTHORIZATION"),
    "x_amz_date": env("AWS_BEDROCK_X_AMZ_DATE"),
    "x_amz_security_token": env("AWS_SESSION_TOKEN"),
})

result := converse(client, {
    "model_id": "amazon.nova-lite-v1:0",
    "messages": [{"role": "user", "content": [{"text": "Say hello."}]}],
})

if result["ok"] {
    print(result["data"])
} else {
    eprint(result["message"])
    exit(1)
}
```

## Native Provider API

Bedrock multiplexes model providers behind regional runtime endpoints. The
client keeps `model_id`, `region`, Converse content blocks, guardrails, and
native responses visible. The caller supplies SigV4 authorization for the exact operation, model path, and serialized body.

```kujo
from bedrock import create_client, converse, invoke_model

client := create_client({
    "region": "us-west-2",
    "model_id": "anthropic.claude-3-5-sonnet-20241022-v2:0",
    "authorization": env("AWS_BEDROCK_AUTHORIZATION"),
    "x_amz_date": env("AWS_BEDROCK_X_AMZ_DATE"),
    "x_amz_security_token": env("AWS_SESSION_TOKEN"),
})

conversation := converse(client, {
    "messages": [{"role": "user", "content": [{"text": "Summarize Kujo."}]}],
})
raw := invoke_model(client, {"body": {"prompt": "Hello from Bedrock."}})
```

## AI SDK integration

No AI SDK factory is advertised yet. Bedrock's model-specific Converse content,
regional endpoint, and SigV4 requirements need a governed generic signing path
before normalized chat integration is safe.

## Authentication and security

Supply the externally signed `Authorization` value and `X-Amz-Date`. For
temporary AWS credentials, pass the matching session token as
`x_amz_security_token`. Requests stay on the configured region's HTTPS Bedrock
runtime or FIPS runtime endpoint and keep redirects disabled. Error messages and
structured details redact the configured authorization and session token.

Converse puts the model ID or ARN in the request route and preserves native
content and guardrail blocks in the body. InvokeModel accepts the native body
directly or under a single `body` key.

## Testing and docs

```bash
bash scripts/release_quality_gate.sh
```

See [`docs/`](docs/) for reports and conformance evidence.
