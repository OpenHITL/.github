# OpenHITL

**OpenHITL** is an open human-in-the-loop approval layer for AI agents, copilots, CLIs, IDE assistants, browser agents, and headless runtimes.

The short version: agent ecosystems already have protocols for client sessions, tool calls, and agent-to-agent tasks. What they still do not have is a clean, reusable, cross-vendor way to ask a human for approval, get a trustworthy decision back, and prove that decision at the execution boundary.

That is what OpenHITL is for.

![schematic-diagram](schematic-diagram.jpg)

## What this project is trying to fix

Today, approvals are fragmented.

One coding agent asks through an editor prompt. Another CLI uses its own approval modes. A browser agent pauses in a completely different way. A headless runtime forwards a request into chat. A multi-agent system stops on an internal `auth-required` state.

The result is predictable:
- inconsistent approval semantics
- no common support for approve / deny / request change / snooze / escalate / revoke
- weak or missing proof that approval actually happened
- poor portability across tools and vendors
- no stable external approval broker target for assistants to integrate with

OpenHITL standardizes that missing seam.

## Core idea

OpenHITL is a **thin brokered approval and oversight layer**.

It does **not** try to replace existing protocols or become a new agent runtime.

Instead, it sits on top of the ecosystems that already exist:
- [ACP](https://agentclientprotocol.com/) for agent ↔ client/editor communication
- [MCP](https://modelcontextprotocol.io/) for model ↔ tool connectivity
- [A2A](https://a2a-protocol.org/latest/) for agent ↔ agent tasks and async workflows
- [ANP](https://agent-network-protocol.com/) as an optional future input for open-agent discovery and identity

OpenHITL adds the missing layer:
1. normalize an approval request
2. evaluate policy
3. route it to a human surface
4. collect a decision
5. issue signed decision proof
6. verify that proof before execution

## Design position

OpenHITL is built around one hard rule:

> The execution boundary must verify a valid decision artifact before acting.

The assistant saying “the user approved it” is not enough.

That makes this project more than a UI prompt pattern. It makes it enforceable.

## What v1 is expected to include

- canonical approval request schema
- canonical decision schema
- request hashing and versioning
- signed decision tokens
- broker API
- event model
- policy input contract
- web console
- Slack and email surfaces
- adapters/profiles for ACP, MCP, A2A, and a local sidecar
- execution-boundary verification
- strong tests for lifecycle, policy, signing, replay, revocation, and edge cases

## What v1 is not

- not a replacement for ACP, MCP, or A2A
- not a universal agent runtime
- not a workflow engine for everything
- not a DID-first identity system
- not a giant federation layer on day one

## Why this approach

Because the practical path is obvious:

- reuse existing ecosystems where they are already good
- standardize only the missing approval contract
- keep the core small
- keep enforcement strong
- keep integration simple

That means:
- **ACP** stays the editor/client layer
- **MCP** stays the tool layer
- **A2A** stays the task layer
- **OpenHITL** becomes the approval and decision-proof layer

## Who this is for

OpenHITL is meant for teams building or operating:
- coding agents and CLI assistants
- IDE copilots
- browser/computer-use agents
- internal agent platforms
- headless runtimes and shells
- MCP servers and gateways
- multi-agent orchestration systems
- enterprise approval workflows around AI actions

## Project principles

- thin overlay, not new runtime
- secure by default
- fail closed
- every material change invalidates prior approval
- approval must be bound to the exact proposed action
- policy is externalized
- execution verifies proof, not claims
- adapters should be easy to add
- surfaces should not change core semantics

## Contributing mindset

Keep the scope disciplined.

If a feature tries to turn OpenHITL into a new runtime, a full orchestration system, or a replacement for ACP/MCP/A2A, it is probably the wrong direction.

If a feature makes approval semantics portable, auditable, verifiable, and easier for agents to integrate with, it is probably the right direction.

## External references

These are the closest adjacent ecosystems and standards:
- [ACP](https://agentclientprotocol.com/)
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
- [A2A Protocol](https://a2a-protocol.org/latest/)
- [Agent Network Protocol (ANP)](https://agent-network-protocol.com/)
- [CloudEvents](https://cloudevents.io/)
- [Open Policy Agent](https://www.openpolicyagent.org/)

## License

TBD
