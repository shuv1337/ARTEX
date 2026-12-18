# Fork review: blast radius of running ARTEX

Notes from a static review of this fork, written so we can decide how tightly to
lock down the environment we build, run and test it in. The question is the blast
radius of the ARTEX app itself, not of the pentest target.

- **Reviewed:** 2026-12-16 (Pacific), commit `cfed4299` on `main`, fork `shuv1337/ARTEX`.
- **Method:** read the compose files, Dockerfiles, runner, sandbox and policy code,
  and the security docs. Nothing was built or run.
- **Not checked:** the fork was taken as unmodified (there is no upstream remote to
  diff against). The agent runtime `Norma` is an external module and was not reviewed.

## Conclusion

Run it in a throwaway VM with outbound filtering, not directly on the workstation.
The default sandbox is well designed, but three things sit outside it: the Docker
socket, the panel's open network position, and untrusted files written into the
checkout.

That is enough for a lab target we control. Go further (separate hardware or an
isolated VLAN) only for targets that may actively attack the tool.

## Components

| Component | What it does | What it holds or can reach |
|---|---|---|
| `artex` (panel) | UI, API, LLM calls, planner, recording proxy on `:8788` | Runs as root in its container. Holds DB credentials, LLM keys, `secret.key`, `jwt.key` and the runner token. Unrestricted outbound network, plus a `host.docker.internal` mapping. |
| `artex-runner` | Creates per-task containers | Mounts the Docker socket, which is host-root equivalent. Its API is narrow (exec, kill, delete, MCP, health), bearer-authenticated, on an internal network. Images and mounts come from runner config, not from the caller. |
| `artex-worker-<id>` | Runs the agent's shell commands | uid 10001, read-only rootfs, no capabilities, `no-new-privileges`, internal-only network, mounts only its task directory. |
| `artex-egress-<id>` | The worker's only way out | Denies by default; allows only operator-approved scope. |
| `postgres` | All state | Password-authenticated, no host port. |

Optional pieces, all off by default: shared browser, Ghidra sidecar, JEPA sidecar,
MCP containers, `egress-guard` overlay, Telegram chat bridge, Kubernetes backend.

## Blast radius by failure

### Worker misbehaves

This is the likely case, through prompt injection from a target.

- It stays within its task directory and the approved scope.
- Private ranges need an explicit CIDR in scope.
- Loopback, link-local, cloud metadata, Docker bridge gateways and Tailscale's
  `100.64.0.0/10` are refused even when scoped.
- The host LAN and the libvirt networks are reachable if we scope them.
- Only operator-approved scope rows grant egress. Scope the agent adds itself is
  coverage-only.

### Worker escapes its container

Workers share the host kernel under plain `runc` with rootful Docker and no
user-namespace remap. A kernel or runtime bug means host root.

### Panel is compromised

- The attacker gets every stored secret and the runner token.
- The panel can already reach the LAN, the tailnet and `host.docker.internal` at
  the network level.
- Agent-driven panel requests (WebFetch, HTTP tools, DNS enrichment, target
  fingerprinting) are limited only by in-process checks, not by the network.
- Remote MCP servers and the shared browser have no network containment.
- `SECURITY.md` lists unresolved symlink races where the root panel reads paths a
  worker can write: `ingest_scan_output`, chat uploads, archive packaging.

### Runner is compromised

Host root, plus control of every other container on the same Docker daemon.

### Host filesystem

- Container root writes `./data`, `./keys` and `./skills` into the checkout.
- Content pulled from targets lands in `./data/tasks`, where coding agents and
  indexers working in the checkout will see it.

### Data leaving

- Target data and transcripts go to the LLM provider.
- Search queries go to the configured search backend.
- Notifications and the Telegram bridge send data out if configured.
- No telemetry found. The update check is off by default.

### Local ports

- The UI binds `127.0.0.1:8787`. All but seven routes need auth (the auth
  endpoints, `/api/health`, `/api/ready`). First login needs the setup token from
  the logs.
- The recording proxy on `127.0.0.1:8788` takes no credentials, so any local
  process can proxy through it.

## Limitations

- **Thin worker toolset.** In the default sandbox mode the worker image has only
  bash, curl, python, git, ffuf and a connect-only nmap shim. Nuclei, sqlmap, httpx,
  hydra, bbot and Playwright are in the panel image, which no longer runs agent
  commands.
- **No raw sockets.** No SYN, UDP or ICMP scans, and no nmap version detection or
  scripts.
- **No browser by default.** The panel's private browser MCP is skipped in sandbox
  mode and the worker image has no Chromium.
- **Temptation to disable the sandbox.** `ARTEX_SANDBOX=off` restores the tools but
  runs agent commands in the panel container, next to the keys and the open network.
- **Landlock is soft by default.** `ARTEX_LANDLOCK=enforce` warns and continues if
  Landlock is unavailable.
- **Prompt-injection defence is advisory.** Tool output is framed with nonce
  markers. The hard controls are scope and approvals, and Turbo mode auto-approves.
- **Provenance.**
  - `main` is explicitly unsupported for security fixes, and so are forks.
  - `go.mod` replaces `Autumn-27/norma` with `BaaRai/Norma v0.4.14`.
  - The Go module path is `Autumn-27/artex` while the README says `BaaRai/ARTEX`.
- **Fork CI.** `.github/workflows/bot.yml` runs an LLM triage bot on issues and PRs
  if Actions is enabled on the fork.

## Recommendations

1. **Use a dedicated VM** with its own Docker daemon. Docker 28 or later is
   required for the isolated task bridges. No Tailscale, shared folders, SSH agent
   or personal credentials inside it. Snapshot before first run.
2. **Filter the VM's outbound traffic at the hypervisor.** Allow the LLM API and
   the lab target. Block the host LAN, the libvirt ranges and the tailnet.
3. **Keep the defaults that matter.** `ARTEX_SANDBOX=required`, no
   `ARTEX_ALLOW_UNISOLATED`, and Turbo, shared browser, KVM passthrough, extra
   binds and interactive shell all off. Set `ARTEX_LANDLOCK=required`.
4. **Use a separate LLM key with a spend cap**, and set `ARTEX_TASK_BUDGET_TOKENS`.
5. **Leave the UI on loopback** and reach it over an SSH tunnel.
6. **Scope the target by exact IP or CIDR** and keep the target gate on.
7. **Build from the checkout**, not the GHCR images. The Dockerfiles pin base
   images by digest and downloaded tools by SHA-256.
8. **Optionally go tighter.** Add the `egress-guard` overlay to restrict the
   panel's network (it needs `NET_ADMIN` and edits the host firewall, which is fine
   in a VM), or run workers under gVisor.

## What was confirmed in code versus taken from docs

Confirmed in code:

- Worker, egress proxy and MCP container specs (`sandbox/docker.go`,
  `sandbox/docker_mcp.go`).
- The runner's five authenticated endpoints and its request validation
  (`sandbox/runner.go`, `sandbox/validate.go`).
- The default-deny and never-allow address lists (`sandbox/policy.go`,
  `sandbox/never.go`).
- Bash routing to the runner with no local fallback (`agent/sandbox.go`).
- The public route list (`server/server.go`).
- Image and tool pinning (`Dockerfile`, `Dockerfile.worker`).

Taken from the project's own docs, not independently verified:

- Panel executor privilege drop and the symlink-race residuals (`SECURITY.md`).
- The traffic capture chain and the recording proxy's lack of destination checks
  (`docs/SANDBOX.md`).
- Landlock behaviour (`docs/LANDLOCK.md`).
- `egress-guard` behaviour (`egress-guard/README.md`).

## Open items for when we pick this up

- Verify the isolation claims at runtime in the VM: worker cannot reach the LAN,
  the tailnet or the panel; egress denials appear in `data/egress-audit/`.
- Decide whether the thin worker toolset is workable, or whether we extend
  `Dockerfile.worker` rather than turning the sandbox off.
- Add an upstream remote and diff, to confirm the fork matches upstream.
- Decide whether to disable Actions on the fork.
