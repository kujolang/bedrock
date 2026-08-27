# AWS Bedrock Provider for Kujo

[![Version](https://img.shields.io/badge/version-0.1.1-black)](https://github.com/kujolang/bedrock/releases/tag/v0.1.1)
[![License](https://img.shields.io/badge/license-MIT-black)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-black)](https://github.com/kujolang/kujo)

Native AWS Bedrock runtime client for Kujo. Preserve region, model ID, and
Converse/InvokeModel request semantics without implementing a second AWS SDK.

## Install

```bash
kujo kennel add github:kujolang/bedrock@v0.1.1
kujo kennel install
```

## 30-second quick start

```kujo
from bedrock import create_client, converse

client := create_client({
    "region": "us-east-1",
    "authorization": env("AWS_BEDROCK_AUTHORIZATION"),
})

result := converse(client, {
    "model_id": "amazon.nova-lite-v1:0",
    "messages": [{"role": "user", "content": [{"text": "Say hello."}]}],
})

print(result["data"])
```

## Native Provider API

Bedrock multiplexes model providers behind regional runtime endpoints. The
client keeps `model_id`, `region`, Converse content blocks, guardrails, and
native responses visible. AWS SigV4 signing is caller-supplied in this early
package; long-lived credentials are never stored or logged.

```kujo
from bedrock import create_client, converse, invoke_model

client := create_client({
    "region": "us-west-2",
    "model_id": "anthropic.claude-3-5-sonnet-20241022-v2:0",
    "authorization": env("AWS_BEDROCK_AUTHORIZATION"),
    "x_amz_date": env("AWS_BEDROCK_X_AMZ_DATE"),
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

Use a short-lived, externally signed `Authorization` value and `x-amz-date`.
The client validates `https://bedrock-runtime.<region>.amazonaws.com`, rejects
embedded credentials/HTTP, and redacts auth values from errors.

## Testing and docs

```bash
bash scripts/release_quality_gate.sh
```

See [`docs/`](docs/) for reports and conformance evidence.
