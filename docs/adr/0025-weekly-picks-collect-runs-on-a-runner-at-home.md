# 0025 — Weekly Picks: the collect job runs on a runner at home

Applies to: the `picks_runner_lxc` role and its `nftables.conf.j2`, the
`picks_runner_*` variables, `lxc_template_file_debian13`, and
`docker_lxc_features`. The README's "picks-runner" section covers
registering it. The workflow is `.github/workflows/weekly-picks.yml` in
`aleromano92/aleromano.com`, whose ADR-0011 covers the other side.

**Why a runner at home.** The Weekly Picks workflow fetches public RSS feeds
and pages. Cloudflare challenges `*.substack.com` from GitHub-hosted runners:
every user agent tried got `403` with `cf-mitigated: challenge`. The home 5G
line, the one stagista goes out on, gets `200` for the same requests.

**Decision.** Only the workflow's *collect* job runs here, on a self-hosted
runner labelled `picks-home`. The *draft* job stays on GitHub's runners.
- **No secret reaches the runner.** Collect checks out the repo without
  keeping credentials, runs `npm ci`, fetches, and uploads an artifact. Its
  `GITHUB_TOKEN` is read-only (`contents: read`) and expires with the job.
  The Claude agent, `CLAUDE_CODE_OAUTH_TOKEN` and the PAT that pushes the
  draft all live in the draft job.
- With the runner down, a manual run with `collect_on: github` still works,
  without the Substack feeds.

**An LXC, not a VM.** The node is a 2013 laptop with 16 GB of RAM, about
6.4 GB of it free, and 4 threads. A VM would reserve its own memory and boot
a second kernel. The container is capped at 1 core, 1 GB and a 10 GB disk,
and shares the host's kernel. So its isolation is an unprivileged container
plus the firewall below, not a hypervisor.

**Nesting stays on; `keyctl` and `fuse` are off.** The brief asked for no
nesting, but Debian 13's systemd 257 needs it to create the namespaces it
sandboxes services in. Debian's own `nftables.service` is one of them
(`ProtectSystem`, `ProtectHome`), and pve-container warns about it since
6.0.19. A firewall that can't load at boot would defeat the point.
`picks_runner_lxc_features: ""` creates the container without nesting, for a
retry on a later Debian. `pct create` sets features only once.

**The egress firewall sits inside the container**, in nftables
(`/etc/nftables.conf`, loaded at boot by `nftables.service`).
- Proxmox's datacenter firewall is off on this node. Turning it on would
  start filtering every guest, and rules on the host's bridge would govern
  every guest too. Inside the container, the rules belong to the role that
  builds it, and a rebuild brings them back.
- **Out:** loopback, replies, and DNS (TCP and UDP 53) to `dns_nameservers`.
  `picks_runner_blocked_ipv4` is dropped: the private ranges, Tailscale's
  `100.64.0.0/10`, link-local, multicast and broadcast. Everything else is
  the internet, and is allowed.
- **No IPv6 out at all.** The LAN answers on link-local `fe80::` addresses
  even without an IPv6 uplink, and a home prefix would change with the 5G
  line. IPv6 is rejected rather than dropped, so a client that tries it first
  falls back to IPv4 at once.
- **In:** loopback and replies only. There is no SSH server: administration
  is `pct enter 115` on the node.
- Jobs run as `runner`, which has no sudo, so a job can't change the rules.
- **It fails closed.**
  - A new ruleset must pass `nft --check` before it replaces the old one.
  - The runner's unit requires `nftables.service`, so the runner doesn't
    start when the rules don't load.
  - Every playbook run checks, from inside the container, that the rules are
    loaded and that `pve` doesn't answer. If either check fails, it stops the
    runner and fails.

**Registration.** The token is single-use and valid for an hour, so it is
never in git or the vault: it's passed with `-e` to the run that registers.
`.runner` in the runner's folder marks a registered runner, and the role
skips registration when it exists. The role is last in `site.yml`: it's the
only one that stops for want of a token, as it does on a fresh node.

**Versions.** `picks_runner_version` and its SHA-256 pin the first install
only. After that the runner updates itself, and the role never reinstalls
over it. GitHub stops sending jobs to a runner that falls more than 63 days
behind, so a pinned runner would need a bump every two months.

**Not backed up.** The guest holds no state, so it isn't in
`backup_guest_ids`. Rebuilding it takes the playbook and a fresh token.

**The repo is public.** A pull request from a fork could add a workflow
that runs on `picks-home`. Rule R7 in aleromano.com covers only the Weekly
Picks workflow. So *Settings → Actions → General → Require approval for all
external contributors* must stay set: no fork's code runs here until it's
been read. That setting lives on GitHub, outside this repo.

**Costs accepted.**
- The runner isn't ephemeral, so a job can leave files behind for the next
  one. Only the collect job runs here. The agent that reads its artifact has
  no shell, web access or credentials, and a validator checks its draft
  (aleromano.com ADR-0011).
- Nesting gives the container a wider view of the host's `/proc` and `/sys`.
