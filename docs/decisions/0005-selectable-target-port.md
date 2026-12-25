# 5. Choose the forwarded port from a list defined on the VM

Status: accepted

## Context
Several apps run on the VM and one of them at a time must be reachable through the tunnel.

## Decision
`TUNNEL_TARGETS` in the agent's env file lists the allowed URLs. The agent reports their ports, the UI
offers them when a session starts, and the server sends back only the chosen port number.

## Consequences
A stolen web password cannot point the tunnel at an arbitrary service. Changing the list needs an
agent restart, not a web deploy. Ports must be unique within the list.
