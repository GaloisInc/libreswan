# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Libreswan is an IKE (Internet Key Exchange) implementation for IPsec, supporting IKEv1 and IKEv2 on Linux, FreeBSD, NetBSD and OpenBSD. It was forked from Openswan 2.6.38, which was forked from FreeS/WAN 2.04. The userland is written in C; the kernel side uses the host OS's IPsec stack (XFRM on Linux, PF_KEYv2 on the BSDs).

## Build system

GNU Make is used throughout (`gmake` on the BSDs, `make` on Linux). The reusable make logic lives under `mk/`; per-OS defaults are in `mk/defaults/{linux,freebsd,netbsd,openbsd,darwin}.mk`. Local overrides go in a top-level `Makefile.inc.local` (not checked in).

Build artifacts are placed in an out-of-tree directory `OBJ.$(OSDEP).$(ARCH)/` (e.g. `OBJ.linux.x86_64/`). `make showobjdir` prints it.

Common targets (run from the repo root):

- `make` / `make all` — build everything including manpages.
- `make base` — build without manpages (faster, fewer deps).
- `sudo make install` / `sudo make install-base` — install to `$(PREFIX)` (default `/usr/local`).
- `make programs` — build the programs only.
- `make check` — recurses into subdirs and runs `local-check`; for the unit-test programs under `testing/programs/` this runs the binary.
- `make clean` / `make distclean` — `distclean` also removes generated test keys and test OUTPUT directories.
- `make rpm` / `make git-rpm` / `make deb` — distribution packaging via `packaging/`.
- `make tags` / `make TAGS` / `make cscope` — index sources for editors.
- `make env` / `make showversion` / `make showobjdir` — introspect the build configuration.

Build features are toggled via `USE_*` make variables defined at the top of `mk/config.mk` (e.g. `USE_IKEv1`, `USE_DNSSEC`, `USE_SECCOMP`, `USE_XFRM`, `USE_PFKEYV2`, `USE_LIBCURL`, `USE_AUTHPAM`, `USE_LABELED_IPSEC`). Setting `USE_FOO=true` adds `-DUSE_FOO` to `USERLAND_CFLAGS` and links `$(FOO_LDFLAGS)`. Set these in `Makefile.inc.local` for persistent overrides.

## High-level architecture

The repository ships several cooperating userland programs plus shared libraries. Kernel IPsec is provided by the host OS — there is no kernel module here.

- `programs/pluto/` — **the IKE daemon**. This is the bulk of the project (~360 files). It implements both IKEv1 and IKEv2 state machines, talks to the kernel SA database via XFRM/PF_KEY, manages connections, runs crypto via NSS, and exposes a control socket. Many files are paired by protocol version: `ikev1_*.c` vs `ikev2_*.c` (e.g. `ikev1_main.c`/`ikev2.c`, `ikev1_message.c`/`ikev2_message.c`, `ikev1_xauth.c`/`ikev2_eap.c`). Core non-versioned modules: `state.c` (SA state), `connections.c` (connection objects), `server.c` (event loop), `demux.c` (incoming-message dispatch), `iface*.c` (UDP/TCP transport), `kernel*.c` (kernel SA/SP plumbing), `crypt_*.c` (crypto helpers wrapping NSS). See `programs/pluto/HACKERSGUIDE` and `docs/`.
- `programs/whack/` — the local control client that speaks to pluto over its UNIX socket. The `ipsec` CLI shells out to whack for most subcommands.
- `programs/ipsec/` — the top-level `ipsec` command (a shell/C wrapper that dispatches to `whack`, `addconn`, `pluto`, init scripts, NSS tools, etc.). Most user-visible subcommands (`ipsec status`, `ipsec up`, `ipsec start`) are documented as separate manpages in this directory.
- `programs/addconn/` — parses `/etc/ipsec.conf` (and `include`d files) and pushes connection definitions into pluto via whack.
- `programs/pluto/` helpers: `_plutorun` (launcher), `_updown*` (route/policy install scripts), `_unbound-hook`, `_import_crl`.
- `programs/{rsasigkey,ecdsasigkey,eddsasigkey,newhostkey,showhostkey}` — key-material utilities backed by NSS.
- `programs/{algparse,cavp}` — algorithm parser and CAVP/FIPS test driver, useful when changing the proposal/IKE-alg code.

Shared libraries (consumed by all the above):

- `lib/libswan/` — the big shared library: parsers (IP addresses, time/data units, hex/base64), proposal/algorithm registry (`ike_alg*.c`), NSS-backed crypto wrappers (`crypt_*.c`), `chunk_t`/`shunk_t`/`hunk_t` byte-slice utilities, IETF constants, enum/name tables, logging helpers, etc. The `_names.c` / `*_sparse_names.c` files are bidirectional enum↔string maps used heavily by logging and `whack`.
- `lib/liblswtool/` — small library of helpers used by command-line tools (logging, exit handling).
- `lib/liblswsd/` — sd_notify / systemd-watchdog shims.
- `include/` — public headers shared between pluto and libswan. Note `ietf_constants.h` (huge, the source of truth for IANA assignments), `ike_alg*.h` (algorithm framework), `constants.h`, plus many small single-type headers (`chunk.h`, `shunk.h`, `deltatime.h`, `id.h`, ...).

Other top-level dirs: `initsystems/` (systemd units, sysvinit/openrc/rc.d/upstart scripts — installation is auto-detected at install time), `configs/` (sample `ipsec.conf`, `ipsec.secrets`, policy files in `/etc/ipsec.d/policies/`), `packaging/` (per-distro spec files and debian/), `docs/` (some design notes — see `pluto-internals.txt`, `PlutoFlow.svg`), `security/` (selinux contexts), `contrib/` (out-of-tree helpers).

### IKEv1 vs IKEv2

Both protocols share the surrounding infrastructure (state DB, connections, kernel interface, crypto, parser) but have distinct state machines and message-handling code. When making protocol-level changes, expect to touch matching `ikev1_*` and `ikev2_*` files, or to deliberately scope to one version. `USE_IKEv1` (default `true`) can disable v1 entirely.

## Tests

Two kinds of tests live here:

1. **Unit-test programs** under `testing/programs/*` (`asn1check`, `ipcheck`, `hunkcheck`, `jambufcheck`, `enumcheck`, ...). Each is a small C program; `make check` builds and runs them via the per-subdir `local-check` rule.
2. **End-to-end "pluto tests"** under `testing/pluto/` — currently ~1400 directories, each a self-contained scenario (e.g. `ikev2-algo-03-aes-ccm/`). A test directory typically contains:
   - per-host `*.conf` / `*.secrets`,
   - `*init.sh` / `*run.sh` driver scripts run on each host,
   - reference `*.console.txt` files that the runner diffs the actual session against,
   - `description.txt`, optional `final.sh`.

   These are run inside libvirt/KVM domains (typically `east`, `west`, `north`, `road`, `nic`) and orchestrated by the Makefile under `testing/kvm/` and the Python runners in `testing/utils/` (`kvmrunner.py`, `kvmresults.py`, `kvmsh.py`). `testing/pluto/TESTLIST` enumerates tests and their expected pass/wip status. There is also a namespace-based runner (`testing/utils/namespace-runner.py`, `nsrun`) that uses Linux netns instead of full VMs.

Common KVM-test workflow (all run from the repo root; see `mk/README.md` and `testing/kvm/README` for setup):

- One-time setup requires `KVM_POOL`, `KVM_SOURCEDIR`, `KVM_TESTINGDIR` in `Makefile.inc.local`, then `make install-kvm-networks install-kvm-domains` (or via `testing/kvm/Makefile` targets such as `kvm-install-test-networks`, `kvm-base`, `kvm-install`).
- `make kvm-install` — build libreswan and install it into all test domains; `make kvm-install-east` for a single domain.
- `make kvm-keys` (or `make clean-kvm-keys kvm-keys`) — regenerate the test X.509 keys under `testing/x509/`.
- `make kvm-test KVM_TESTS=testing/pluto/<glob>` — run a specific subset of tests unconditionally.
- `make kvm-check` — run only tests that have not yet passed (useful for sweeping the full suite).
- `make kvm-results` / `./testing/utils/kvmresults.py testing/pluto` — summarize results; pass a baseline directory as a second arg to diff against. Per-test output lands in `testing/pluto/<test>/OUTPUT*/`.
- `make kvmsh-east` (or `./testing/utils/kvmsh.py east`) — shell into a running domain; escape with `^]`.
- `make kvm-clean` — wipe the in-domain build dir.

When iterating on a single test, the typical loop is `make kvm-install-east kvm-install-west kvm-test KVM_TESTS=testing/pluto/<dir>`.

## Working in this codebase

- The repo follows a strict "no comments unless they add value" style and a distinctive house formatting (tabs, K&R, snake_case, long enum/name tables). Match the surrounding file.
- Algorithm changes almost always touch `lib/libswan/ike_alg*.c`, the matching `include/ike_alg*.h`, and the proposal parser (`lib/libswan/proposals.c`). The `algparse` and `cavp` programs are deliberately built to exercise this code without spinning up pluto.
- Logging goes through the `llog*()` / `ldbg*()` family from `<lswlog.h>` rather than `printf`/`fprintf`; enum values get their printable form from the generated `*_names` tables.
- Crypto is always via NSS — there is no in-tree implementation of AES/SHA/etc. and no OpenSSL dependency.
- After modifying a pluto state-machine transition, expect to update both a `testing/pluto/<dir>/*.console.txt` reference file and possibly the `TESTLIST` entry. `testing/utils/sanitize.sh` / `re-sanitize.sh` regenerate sanitized console output from raw run logs.
