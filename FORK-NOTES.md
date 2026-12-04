# Secure TCP compatibility branch

This repository is a direct fork of [the official RustDesk Server repository](https://github.com/rustdesk/rustdesk-server). The `fix/secure-tcp-pr734` branch preserves an existing upstream pull request while an official release containing the required compatibility fix is awaited.

## Contents

- [Source and attribution](#source-and-attribution)
- [Relationship to the observed deployment](#relationship-to-the-observed-deployment)
- [Checkout and validation](#checkout-and-validation)
- [Return to an official release](#return-to-an-official-release)
- [Terms and abbreviations](#terms-and-abbreviations)

## Source and attribution

- Upstream pull request: [rustdesk/rustdesk-server#734](https://github.com/rustdesk/rustdesk-server/pull/734), authored by [NotOfficer](https://github.com/NotOfficer).
- Preserved pull request head: `39b1b3f61b1d48da82e91ac4104dba1abcd3d452`.
- Pull request base in the official repository: `08cd4428a788bf9fbf31aee216c4b6dddd6b194d`.
- The eight original pull request commits and their authorship are retained without rewriting.
- `master` is the unchanged official source snapshot `a04cdde016751bf97b6be455e647edf7248a9ff9` copied at fork creation; updates are manual. The preserved branch is based on the pull request's original base; it has not been rebased onto that newer `master`.
- The upstream AGPL-3.0 license remains in [LICENSE](LICENSE).

The primary required behavior is the TCP key exchange used by signed-in clients. The upstream pull request addresses `Failed to secure tcp: deadline has elapsed`, including version 1 of the key exchange. The complete pull request is retained, including its IPv6, WebRTC and UDP support, dependency update, tests and subsequent nonce-handling fix; this branch is not a newly extracted TCP-only patch. See [the transport documentation](docs/modern-transports.md).

## Relationship to the observed deployment

The deployment inspected on 2026-12-04 runs `hbbs 1.1.17`. Its deployment manifest records:

**Table 1. Identity recorded for the observed hbbs deployment.**

| Item | Recorded value |
| --- | --- |
| Source commit used by the deployed build | `d47b89fcc7e153f18c2d132ec59ed947578ffb14` |
| Corresponding upstream PR head | `39b1b3f61b1d48da82e91ac4104dba1abcd3d452` |
| Deployed hbbs SHA-256 | `f09487e75df4835758f88e7dd1e42904af1b67ebb3726b556212f37a598614e2` |

The running executable's SHA-256 was checked against the manifest summarized in Table 1. Git blob IDs and modes were compared between the two source commits for 18 paths in total: all files under `src/`, the `libs/hbb_common` submodule reference, `.cargo/config.toml`, `.gitmodules`, `Cargo.toml`, `Cargo.lock` and `build.rs`; all matched. This establishes identity for the compared server source and build inputs. It does not claim that every file in the two repository trees is identical or that a fresh build will be byte-for-byte identical.

The observed deployment uses the following transport switches:

```text
SECURE_TCP=Y
IPV6_PUNCH=N
WEBRTC=N
UDP_PUNCH=N
```

This source-preservation change does not deploy software. The existing relay binary and separate account API are outside this repository change. Private keys, account databases, credentials and host-specific configuration belong in private operational backups.

## Checkout and validation

Clone this branch with its pinned submodule:

```sh
git clone --branch fix/secure-tcp-pr734 --recurse-submodules https://github.com/applicate2628/rustdesk-server.git
```

For the exact preserved patch without this note, check out `39b1b3f61b1d48da82e91ac4104dba1abcd3d452` and run `git submodule update --init --recursive`.

The preservation checks verify fork parentage, commit identities, source and build-input equality, and published readback. A new compile, a full test-suite run and an interactive remote-desktop session are not part of this preservation operation. Upstream's reported test results remain attributed to the upstream pull request.

## Return to an official release

Keep this branch available until a tagged official release includes the required secure TCP behavior and that release has been verified with the deployed clients. A merged pull request alone is not evidence that a published release contains the fix. Record the selected release and validate signed-in connection establishment before replacing the running server. Preserve the existing identity data and rollback material under their private operational owner.

## Terms and abbreviations

- **hbbs:** the RustDesk registration and rendezvous server.
- **TCP:** Transmission Control Protocol.
- **UDP:** User Datagram Protocol.
- **IPv6:** Internet Protocol version 6.
- **WebRTC:** Web Real-Time Communication.
- **API:** application programming interface; a separate service here.
- **PR:** pull request.
- **SHA-256:** a digest used here to identify the deployed executable.
