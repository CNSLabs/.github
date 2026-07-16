# CNS Labs

CNS Labs builds [Shodai](https://shodai.network), a system for machine-readable agreements with explicit participants, inputs, states, transitions, authorization, and verifiable history.

## Start here

| Goal | Public entry point |
| --- | --- |
| Understand Shodai | [shodai.network](https://shodai.network) |
| Choose an integration path | [Developer documentation](https://docs.shodai.network/integration-surfaces) |
| Get a testnet API key | [Developer Portal](https://developers.shodai.network/portal) |
| Connect an AI agent | [MCP quickstart](https://docs.shodai.network/sdks/quickstart-with-mcp) |
| Build a TypeScript application | [TypeScript SDK quickstart](https://docs.shodai.network/sdks/quickstart-with-typescript-sdk) |
| Explore the product experience | [Shodai Agreements app](https://app.shodai.network/agreements) |

## Public repositories

| Repository | Role | Use it when |
| --- | --- | --- |
| [agreements-api-sdk](https://github.com/CNSLabs/agreements-api-sdk) | Primary SDK and MCP integration surface | You are building a TypeScript application, connecting an agent, or studying the supported API lifecycle. |
| [agreements-protocol-evm](https://github.com/CNSLabs/agreements-protocol-evm) | EVM execution engine and direct-onchain SDK | You are developing contracts, testing the engine, or intentionally integrating below the hosted API layer. |
| [agreements-standard](https://github.com/CNSLabs/agreements-standard) | Agreement JSON schema and authoring model | You are authoring or inspecting agreement definitions independently of an execution surface. |
| [shodai-basic-agreements-app](https://github.com/CNSLabs/shodai-basic-agreements-app) | Standalone reference application | You want a self-contained example that uses the public Agreements API client. |
| [repo-discussions](https://github.com/CNSLabs/repo-discussions) | Experimental agent-first repository discussion protocol | You are evaluating repository-native collaboration tooling. It is not required for Shodai integration. |

The main agreement stack flows from authored definitions to execution and product integration:

```text
agreements-standard
        ↓
agreements-protocol-evm
        ↓
agreements-api-sdk (TypeScript SDK + MCP)
        ↓
applications and agent workflows
```

## Machine-readable entry points

- [Documentation index for agents](https://docs.shodai.network/llms.txt)
- [Shodai agent skill](https://docs.shodai.network/skill.md)
- [OpenAPI specification](https://docs.shodai.network/openapi.json)
- [MCP server card](https://shodai.network/.well-known/mcp/server-card.json)
- Hosted Agreements MCP: `https://shodai.network/mcp`

Direct contract integration remains available. Builders who want the supported product path should begin with the SDK or MCP quickstart and use the EVM repository only when they intentionally need the lower-level engine surface.
