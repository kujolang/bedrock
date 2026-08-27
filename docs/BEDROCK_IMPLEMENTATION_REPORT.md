# AWS Bedrock Implementation Report

## Executive Summary

Native regional Bedrock runtime client for Converse and InvokeModel.

## Official API Evidence

- https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html
- https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html
- https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html

## Evidence Date

2026-08-27.

## Protocol Classification

MANAGED CLOUD PLATFORM with a provider/model multiplexing runtime.

## Native Center of Gravity

Regional model invocation with model-specific Converse content blocks or
InvokeModel bodies.

## Native API Coverage

Converse and InvokeModel, region/model configuration, caller-supplied signed
headers, and native response/error preservation.

## AI SDK Applicability Matrix

| Operation | Classification |
|---|---|
| Converse | NATIVE ONLY in this release |
| InvokeModel | NATIVE ONLY |
| Embeddings | NATIVE ONLY / not claimed |

## Public Exports

`create_client`, `converse`, and `invoke_model`.

## Kujo Requirement / Dependencies

Kujo `>= 1.0.2`; no AI SDK dependency. A safe generic SigV4 primitive is not
introduced by this provider package.

## Authentication / Security

AWS SigV4 authorization and `X-Amz-Date` are caller-supplied, sent only to the
configured regional HTTPS endpoint, and redacted in errors. Region validation,
embedded credentials, and remote HTTP are blocked. No AWS SDK or long-lived
credential store is implemented.

## Tests / Distribution

Three deterministic native tests pass offline. Clean-room Kennel install,
lockfile reinstall, installed root smoke, and immutable v0.1.0 release are
recorded after shipping.

## Live Validation

SKIPPED — credentials/environment unavailable.

## AI SDK Changes / Kujo Changes / Kennel Changes

None.

## Contract Conformance

See `BEDROCK_PROVIDER_PACKAGE_CONFORMANCE.md`.

## Limitations

The package does not implement AWS credential discovery, SigV4 signing,
Guardrails, Agents, Knowledge Bases, or model-specific response normalization.
