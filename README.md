# Kaigi FreeBSD port

This repository maintains the FreeBSD port for
[Kaigi](https://github.com/freegateway/kaigi), the FreeGateway Project’s
self-hosted video conferencing application.

The repository root is the port directory. It contains the Makefile, checked
source and dependency hashes, locked npm extraction rules, package messages,
service script, log rotation configuration and supplementary packing list.
Application code, configuration examples, administrator manuals and the
application-specific fail2ban filter belong to the Kaigi repository.
The filter and PF/IPFW setup README install under
`/usr/local/share/kaigi/fail2ban/`; enabling blocking remains an administrator task.

## Installation and testing

Copy this port into `www/kaigi` in your ports tree or Poudriere overlay, then
build and test `www/kaigi` using your usual Poudriere configuration. The port
requires `www/mediasoup` version 3.34.1 or newer and Node.js 26.

The service is `kaigi`; every instance's settings live under
`/usr/local/etc/kaigi/NAME/`.
Configure users, meeting permissions, TLS and media addresses before starting
it. See the installed `kaigi(8)`, `kaigi.conf(5)` and `kaigi-ldap.conf(5)` manuals.

## Named instances

The flat named-instance layout requires Kaigi 0.7.0 or newer.
The service refuses starts on older application code.

Set `kaigi_instances="staff public"` in rc.conf, and provision separate
`/usr/local/etc/kaigi/staff` and `public` configuration trees.
For one instance use `kaigi_instances="staff"`. A missing or empty list rejects
start/restart; there is no default instance. Package templates and a provisioning
README live in `example/`; copy to a new named directory, rename and
configure the required .sample files. Templates are never enabled automatically.
Use `service kaigi restart staff`; omitting the name acts on the whole list.
Each instance needs its own web socket/public URL and non-overlapping TCP/UDP media
ranges. Separate service accounts are optional but recommended for isolation.
Preflight checks the entire configured list before any restart stop phase, under
a service-wide lock. Live allocation snapshots cover settings changed since an
instance started. Startup waits for worker/HTTP readiness; failed launches return
nonzero. Explicit stop/status remains available for removed instances.

Run `node --test tests/test-rc.cjs` to check dispatch and preflight behavior.
The tests cover direct and boot-sourced invocation, including both boot action
prefixes and single/multiple instances. The native rc.subr/daemon lifecycle and
log-reopening test runs only as root on FreeBSD, in temporary directories with
loopback-only fixture servers; its initial start uses the real sourced dispatcher.

For static checks in the port checkout, run
`/bin/sh -n files/kaigi.in && shellcheck --shell=sh --enable=quote-safe-variables files/kaigi.in`.
For the installed service, run
`/bin/sh -n /usr/local/etc/rc.d/kaigi && shellcheck --shell=sh --enable=quote-safe-variables /usr/local/etc/rc.d/kaigi`.
Install ShellCheck from `devel/hs-ShellCheck` (`pkg install hs-ShellCheck`).
The source directive excludes rc.subr from ShellCheck analysis because its
dynamic tests are not understood by ShellCheck; FreeBSD sh remains the syntax
authority. Documented directives on individual callback definitions and framework
assignments suppress only verified indirect-use diagnostics. Do not add global
SC2034/SC2329 exclusions: new unused variables and functions should remain visible.
These checks complement the lifecycle tests; they do not validate boot behavior.

The service lock re-entry uses the service path supplied by rc.subr, captured
before reading rc.conf, with an absolute direct-invocation fallback. During boot,
$0 may name /etc/rc and must not be used as the service path. If executable bits
were temporarily removed from the installed Kaigi rc script to isolate a boot
loop, restore mode 0755 only after installing the corrected script.

Kaigi 0.8.0 supports direct HTTPS or hostname-based HTTPS reverse proxies with
private TCP or Unix-socket backends. See the installed INSTANCES.md and
kaigi.conf(5) for trusted forwarding, socket ownership and HAProxy examples.
Each Unix socket needs a safe parent visible to both processes; the rc-managed
runtime directory is recommended. For a separate proxy account, deliberately
configure the service primary group, proxy membership and socket mode 0660.
Existing socket paths fail startup rather than being deleted automatically.
WebRTC media still uses separate TCP/UDP allocations.

These are repository maintenance tests, not package files or build requirements.
Deployment source archives include `tests/` so the deployment script can run
them before omitting them from the final FreeBSD port directory.

## Source and dependencies

`GH_TAGNAME` selects an exact Kaigi commit. `distinfo` records the checksums and
sizes of its source archive and npm inputs. `npm-deps.mk` preserves the
application lockfile’s production dependency paths; mediasoup is provided by
the separate FreeBSD port. No npm lifecycle scripts run during packaging.

The initial import is based on `kaigi-0.1.0_2.tar.gz`, pinned to application
commit `4a4acc3d1f4e279543b90fe88a276f322d4e06da`. Its application and dependency
pins are unchanged. Manuals and configuration templates are read from that
pinned source rather than duplicated under `files/`. This works with the
current application pin as well as the proposed repository separation.

## Maintenance

Preserve the maintainer’s Makefile formatting and FreeBSD adaptations. Update
the application pin and checksums together, review dependency changes, and
validate the result in Poudriere. Application development and port revisions
are maintained separately; the port does not track a moving application branch.

Run `make corresponding-source` in the port directory to collect this port and
its checksummed inputs. The package links to the matching
[GitHub release](https://github.com/freegateway/kaigi-freebsd-port/releases):
use the package name (including any revision) as the tag and publish the
archive as `${PKGNAME}-source.tar.xz`. Include the matching mediasoup port
and other required source and build material for the deployed combination.
A repository link alone does not identify the complete Corresponding Source
of a particular installation.

Application and bundled-component copyright and licence notices remain with
their source. This repository’s licence is in [LICENSE](LICENSE).
