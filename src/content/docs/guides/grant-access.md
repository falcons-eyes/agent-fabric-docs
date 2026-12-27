---
title: Grant scoped access
description: Mint a short-lived capability token for one action on one service, hand it to a teammate, and let it expire instead of reconfiguring anything.
sidebar:
  order: 4
---

A capability is a **signed token for one action on one service, with an expiry**.
It is not a network hole and not an account: nothing about the service changes
when you issue one, and nothing needs changing when it expires.

```sh
fabric grant llm://codegen-llm --action invoke --ttl 30m
```

The output is the token. Give it to whoever needs the access.

## Who can grant access

You can grant access to services on machines you enrolled. Workspace owners and
admins can grant access to any service. To let someone else grant access to one
of yours, add them to that service:

```sh
fabric service issuers codegen-llm --add teammate@example.com
```

If you joined a machine before 27 December 2026, the workspace has no record of
who enrolled it. An owner or admin can still grant access to its services. To do
it yourself, register the machine again under the name it already has, restart
the tunnel, and then publish its services again:

```sh
fabric join --name <machine>
sudo -E fabric down
sudo -E fabric up
```

:::note
`fabric service issuers` and `fabric grant revoke` need a `fabric` release newer
than v0.1.36. Run `fabric version` to see yours and `fabric update` to get the
latest.
:::

## Using it

The holder exchanges the token for the live coordinates of the service:

```sh
fabric resolve codegen-llm --action invoke --cap <token>
```

The gateway checks the capability before answering. A resolve without a valid
token is refused, so the token — not network position — is what grants reach.
From there the caller talks to the service directly over the mesh; the exchange
is the last time the control plane is involved.

## Your own machine: skip the token

When the caller is **you**, on the machine that runs the gateway, minting and
pasting a token every ten minutes guards nothing. Run the gateway in self-serve
mode instead and point the SDK at it with any placeholder key:

```sh
fabric gateway proxy --self-serve
```

```sh
export OPENAI_BASE_URL=http://127.0.0.1:7777/gw/<network>/codegen-llm
export OPENAI_API_KEY=local
```

Each request that carries no capability gets one minted on your session and
renewed before it expires, for as long as the gateway runs. The base URL keeps
working; nothing to re-grant. A request that carries a real capability is still
authorized by that capability, so a teammate's token works through the same
gateway.

Self-serve covers the services you may grant access to. For anyone else's, use a
token they give you.

Self-serve only binds to loopback. Anything that can reach the port can reach
every service your session can, so the gateway refuses to self-serve on an
address other machines could reach.

## Choosing the action

Name the service with its kind, as in `llm://codegen-llm`. If you leave out
`--action`, you get the usual one for that kind. For `mcp` that covers connecting,
listing tools and calling them.

The action must match what the caller will actually do. Granting more than they
need is the whole thing this mechanism exists to avoid.

| service kind | usual action |
|---|---|
| `llm`, `router`, `endpoint` | `invoke` |
| `mcp` | the method names, such as `tools/list,tools/call` |
| `a2a` | `delegate` |
| `tcp` | `connect` |

## Choosing a lifetime

`--ttl` defaults to **10 minutes**, which is right for handing someone a token
in chat while they are at their keyboard. Longer lifetimes are for automation
that cannot be re-issued interactively.

```sh
fabric grant mcp://local-files --ttl 8h
```

A token can last 7 days at most. Prefer a short lifetime and a re-issue over a
long one you will forget about.

To end a token early, revoke it:

```sh
fabric grant revoke <token>
```

Other tokens for the same service keep working. A gateway that accepted the token
in the last few minutes can still let a call through while it checks again. After
that check it refuses the token. To have it refused at once, run the gateway with
`fabric gateway proxy --auth-cache=false`; every call then waits for the control
plane.

Owners and admins can also revoke by the id that `fabric grant` prints.

:::note
For access that someone outside your workspace will use for days, create a demo
room instead of a raw token. It has an owner, a clock you can extend and a usage
counter. See
[Give a customer a demo](/guides/customer-demos/).
:::

## Scoped services

If a service was published with `--scope`, the gateway only accepts tokens that
carry that scope. `fabric grant` adds it for you. If you change a service's
scope, tokens issued for the old one stop working.

```sh
# on the machine hosting it
fabric serve http://127.0.0.1:8080 --name payroll-api --kind endpoint --scope finance

# when granting
fabric grant endpoint://payroll-api --action invoke --ttl 1h
```

A caller without the scope gets a refusal from the gateway, not a timeout.

## Scripting it

`--json` gives a parseable result rather than the human-readable block:

```sh
TOKEN=$(fabric grant llm://codegen-llm --action invoke --ttl 15m --json | jq -r .token)
fabric resolve codegen-llm --action invoke --cap "$TOKEN" --json
```

## What the cloud learns

The control plane mints and verifies the capability, so it knows **that** a
token was issued for a resource and an action, and it counts the resolve. It
does not see the traffic that follows — the caller reaches the service directly
over the encrypted mesh.

## Next

- [Give a customer a demo](/guides/customer-demos/) — revocable access with an owner.
- [Troubleshooting](/guides/troubleshooting/) — when a resolve is refused.
- [`fabric grant` and `fabric resolve` reference](/reference/cli/).
