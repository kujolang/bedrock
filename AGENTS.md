# Agent Guidance

- Native entrypoint: `src/bedrock.kujo`.
- Preserve Bedrock region/model/provider distinctions and native content blocks.
- Do not implement an ad-hoc AWS signer or add Bedrock branches to AI SDK core.
- Keep supplied auth redacted and fixture tests offline.
