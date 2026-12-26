# taciturn — site copy

The text of https://taciturn.forkcloser.org/, one section per heading below, in the order
the page shows them. Every factual claim carries its source in a `(src: …)` parenthesis,
to strip when the text is set: a file in forkcloser/taciturn at v0.5.0, a `taciturn`
usage line, or a document outside the project with its URL. Every command is for the
pinned release, v0.5.0, and runs as pasted on a Mac that has the bundle on its `PATH`
(the Install section puts it there).

## Hero

**h1:** An ssh-agent for keys held by the Mac's Secure Enclave, or encrypted to it.
(src: README.md, first paragraph)

**Lede (27 words):** For unattended work, a coding agent pushing and signing as a bot:
no key is used without this Mac's Enclave, and a policy says what it signs.
(src: README.md, first paragraph and "Two kinds of key"; docs/design.md, "Goals" 1 and 2)

**Terminal block** (8 lines; the comment on each line is what the reader gets from it):

```bash
taciturn key create bot -kind enclave-p256 -use locked -peers path=/usr/bin/ssh,path=/usr/bin/ssh-keygen   # a key made inside the Enclave that signs with the screen locked; the line printed is what GitHub takes
ssh-keyscan github.com > github.keys 2>/dev/null                                                           # GitHub's host keys, to pin; compare them with the fingerprints GitHub publishes
taciturn key allow bot -user git -host github.com -known-hosts github.keys                                 # bot may authenticate to github.com as git, and nowhere else
taciturn key sshsig bot -namespace git                                                                     # and sign commits and tags
export SSH_AUTH_SOCK="$HOME/Library/Application Support/taciturn/agent.sock"                               # ssh and ssh-keygen now ask taciturn
ssh -o IdentityFile=none -T git@github.com                                                                 # the connection is bound to GitHub's host key, and checked against the policy, before anything is signed
ssh -o IdentityFile=none -T git@gitlab.com                                                                 # refused: at a host the policy does not name, no key is even offered
taciturn log -key bot                                                                                      # every request: which process, which key, which host, allowed or refused
```

Sources, line by line:

1. `key create NAME -kind enclave-p256|wrapped-p521 -use locked|unlocked -peers
   ENTRY[,ENTRY]` is the usage line (src: internal/cli/cli.go, `usage`); `-kind` is
   required and has no default (src: docs/design.md, decision 24; internal/cli/keys.go,
   `errKind`), and `enclave-p256` is the key the Enclave makes and holds (src:
   docs/design.md, "Keys", the `-kind enclave-p256` entry); `-peers` is required since v0.3.0 and no default
   exists (src: docs/design.md, decision 3; https://github.com/forkcloser/taciturn/pull/14;
   internal/cli/keys.go, `errPeers`); `path=` entries are absolute paths or globs as the
   peer's executable is reported (src: internal/cli/keys.go, `validPeer`;
   docs/design.md, "Policy", `peers`); Apple's `ssh` and `ssh-keygen` live at
   `/usr/bin` and sign as `com.apple.ssh` / `com.apple.ssh-keygen` (src:
   `codesign -dv /usr/bin/ssh` and `codesign -dv /usr/bin/ssh-keygen`, macOS 27.0.1); `-use locked` is the class that
   signs while the screen is locked, until reboot (src: internal/cli/keys.go, the `-use`
   flag text; docs/design.md, F7, F18); `key create` prints the public key in
   authorized-keys form (src: internal/cli/keys.go, `keyCreate`, the `Fprintf`).
2. `ssh-keyscan` writes known_hosts lines, which is what `-known-hosts` reads (src:
   internal/cli/keys.go, `keyAllow`, `hostKeysFrom`). GitHub's fingerprints:
   https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints
3. `key allow NAME -user USER -host HOST -known-hosts FILE` (src: usage); the host keys,
   not the name, are what the agent checks (src: docs/design.md, "Policy",
   `destinations`); the command prints `bot may authenticate to github.com as git (N host
   keys)` (src: internal/cli/keys.go, `keyAllow`).
4. `key sshsig NAME -namespace NS` (src: usage); `git` is the namespace of commits and
   tags (src: internal/cli/keys.go, the `-namespace` flag text).
5. The socket path (src: internal/cli/cli.go, `resolve`: `~/Library/Application
   Support/taciturn/agent.sock`; docs/design.md, decision 6).
6. `IdentityFile=none` loads no key files, so only the agent's keys are offered (src:
   ssh_config(5), IdentityFile: "an argument of none may be used to indicate no identity
   files should be loaded", https://man.openbsd.org/ssh_config.5). ssh 8.9 and later
   send the server's host key and its proof to the agent before listing identities, and
   the agent verifies the proof and checks the key against the policy before any
   signature (src: docs/design.md, F8 and "The agent's decision" rules 2, 4 and 5).
7. At a bound host the policy does not name, the identities answer lists no key (src:
   docs/design.md, rule 4; internal/agent/connection.go, `identities`, the `hidden`
   count). GitLab is an example; any host not in the policy behaves the same.
8. `log [-follow] [-json] [-key NAME]` (src: usage); the record's fields (src:
   docs/design.md, "The audit log"; internal/agent/connection.go, `audit`).

## Why

### The Enclave holds the key, or the key that decrypts it

A key's kind is chosen when it is made (src: usage; docs/design.md, decision 24).
`enclave-p256` is ECDSA P-256, the one curve the Enclave signs with: the Enclave makes the
key and keeps it, with no export path at all (src: README.md, "Two kinds of key";
docs/design.md, F1, and "Threat model", "extract an enclave key" under Cannot).
`wrapped-p521` is ECDSA P-521, for where a larger curve is wanted: it is kept encrypted to
an Enclave key made for it alone, and decrypted in the agent's process for the time of one
signature (src: README.md, "Two kinds of key"). That costs what the first kind does not:
the key is in the agent's memory while it signs, whoever can sign code with taciturn's
access group can decrypt it, nothing is claimed against root, and at rest it is as strong
as P-256, the curve that encrypts it, and no stronger (src: docs/design.md, "Threat
model", the paragraph "What the wrapped kind gives up", all four; F27 for the
encryption). A disk image, a backup or another Mac gets nothing while P-256 holds: a key
of either kind opens only with this Mac's Enclave (src: docs/design.md, F3, "Keys", and
"Threat model", the row "A disk image, a backup, another Mac").

### A signature only for what the key may do

Each key carries its own policy: which hosts it may authenticate to, as which user, pinned
to the hosts' keys; which `ssh-keygen -Y sign` namespaces it may sign in; which programs
may ask (src: docs/design.md, "Policy, and the decision the agent makes"). The agent reads
the destination OpenSSH binds to the connection, the user in the authentication request
and the namespace in a signature request, and answers only inside the policy; at any other
host the key is not offered (src: README.md, "A signature only for what a key is allowed to
do"; docs/design.md, rules 4 to 6). A forwarded agent gets nothing, and a client cannot
add, remove or lock keys: to its clients the agent is read-only, and the policy is edited
from the shell (src: docs/design.md, rules 3 and 7).

### Every use recorded

One line per request, allowed or refused: the process that asked, by path and signing
identity, the key, the host and user or the namespace, and the rule that decided (src:
docs/design.md, "The audit log"; internal/agent/connection.go, `audit`). A refused client
is told nothing but failure; the reason is in the log (src: docs/design.md, "Policy", last
paragraph before "What this buys"). Nothing is asked of the Enclave for a request a rule
refused, so the log is also the record of what was not signed (src: docs/design.md, "The
audit log", first paragraph, last sentence). `taciturn log` prints it, `-follow` tails it, `-json` passes
it through (src: usage).

## How it works

**The agent.** One binary, `taciturn`, running as a user LaunchAgent,
`org.forkcloser.taciturn`, on a fixed socket, `~/Library/Application
Support/taciturn/agent.sock`; `taciturn install` writes the LaunchAgent and starts it,
`status` and `doctor` report on it (src: README.md, "One binary"; internal/launchd/
launchd.go, `Label`; internal/cli/cli.go, `resolve` and `usage`). It ships as
`Taciturn.app`, signed with a Developer ID, because the keychain access group needs a
signed bundle; it is a command-line tool that happens to live in one, run by path, never
through the Finder (src: docs/design.md, "Distribution", first bullet, F13, F15).

**Keys.** Made by `taciturn key create`, each with a kind and a class chosen at creation.
The class is `locked`, which signs while the screen is locked, until the next boot, or
`unlocked`, which signs only while the session is unlocked (src: internal/cli/keys.go,
the `-kind` and `-use` flag texts; docs/design.md, F5, F7, and "Keys": a wrapped key's
class is its Enclave key's). The Enclave key of either kind lives in the data-protection
keychain under taciturn's own access group, where a process not signed with that group
cannot even see it; what is on disk under `~/Library/Application Support/taciturn/keys`
is a record of name, class, public key and policy, and for a wrapped key the encrypted
key: no key material in the clear (src: docs/design.md, "Keys", "The enclave key, of
either kind, is then stored" and "What is on disk", F13, F14, decision 12;
internal/cli/cli.go, `resolve`).

**Policy.** Three lists per key. Destinations: a user, a host, and the host's keys copied
from a known_hosts file by `key allow`; the keys are the truth, since the protocol carries
the server's key and never its name. Namespaces: what `key sshsig` allowed. Peers: who may
ask, as `any`, a `path=` glob on the executable, or an Apple code-signing requirement,
stated at creation and edited by `key peers` (src: docs/design.md, "Policy"; usage;
`key create` refuses without `-peers` since v0.3.0: decision 3). The
agent reads the store on every request, so an edit from the shell is live at the next
request, with no reload and no second copy of the state (src: docs/design.md, "Keys", "The
agent reads the store on every request").

**The log.** JSON lines in `~/Library/Logs/org.forkcloser.taciturn/audit.log`, the agent's
only output: time, connection, peer process, request, key, binding, outcome and rule (src:
docs/design.md, "The audit log"; internal/cli/cli.go, `resolve`).

**Unattended sessions.** A sandboxed session reaches the socket and not the Enclave: it
uses a key through the agent, inside the key's policy, and cannot make a key, use one
without the agent or take one out, even if it could read the key records (src:
docs/design.md, F6, F26, F27, and "Threat model", first row, Cannot, for either kind). What
it can do is destroy one: the binary of an earlier release, still public and signed,
deletes a key's keychain item from inside the sandbox. Nothing is signed by that and
nothing leaves the Mac; the key is gone and a new one has to be made (src: docs/design.md,
F26, "Threat model", first row, Can, and the paragraph "What F26 leaves open", decision 26:
the releases are v0.2.0 through v0.4.0, public at
https://github.com/forkcloser/taciturn/releases on 2026-12-25; the page names no other
version than the pinned one, so it says "an earlier release"). The session's `ssh` is
pointed at the socket with `IdentityAgent`, or `SSH_AUTH_SOCK`, and a `locked` key keeps
signing after the screen locks, which is when unattended work happens (src: docs/design.md,
"Why", first paragraph; F7 and F18 for an enclave key. For a wrapped key, F27 as it is
after the tag, measured 2026-12-24 with the agent of v0.5.0-rc.2:
https://github.com/forkcloser/taciturn/blob/118c27a14972167e3db9ebcacded92ff3c6f54f2/docs/design.md). The client must be OpenSSH 8.9 or later, Apple's included: a
client that does not bind the connection gets no authentication signature (src:
docs/design.md, F8, decision 4).

**Rotation.** `key rotate NAME` makes a successor with the same class and policy, of the
same kind unless `-kind` names the other, and serves both; `key signers NAME -principal
EMAIL` prints the allowed-signers line with its validity window, so commits the old key
signed keep verifying and commits it signs after its retirement do not; `key retire` stops
serving a key, `key delete` removes it and reminds you to revoke it on GitHub (src: usage;
docs/design.md, "Key rotation", the first paragraph and steps 1, 3 and 4;
internal/cli/keys.go, `keySigners`).

## Install

**Requirements, one line:** An Apple silicon Mac on macOS 15 or later (src: README.md,
"darwin/arm64 only"; hack/bundle.sh, `LSMinimumSystemVersion` 15.0).
Clients: OpenSSH 8.9 or later; the `ssh` and `ssh-keygen` macOS ships qualify (src:
docs/design.md, F8 "8.9 and later"; `/usr/bin/ssh -V` on macOS 27.0.1 prints OpenSSH_10.3p1.
What macOS 15 ships was not read for this page).

```bash
curl -LO https://github.com/forkcloser/taciturn/releases/download/v0.5.0/taciturn_0.5.0_darwin_arm64.tar.gz
gh attestation verify taciturn_0.5.0_darwin_arm64.tar.gz --repo forkcloser/taciturn --source-ref refs/tags/v0.5.0 --signer-workflow farcloser/limen/.github/workflows/limen-release-apple.yaml
mkdir -p ~/Applications && tar -xzf taciturn_0.5.0_darwin_arm64.tar.gz -C ~/Applications
export PATH="$HOME/Applications/Taciturn.app/Contents/MacOS:$PATH"
taciturn install
taciturn doctor
```

Comments for the block, one per line, in order: the one release asset, the bundle and
nothing else; the attestation GitHub recorded when the release was built, checked against
this repository, the tag and the workflow that signed it; the bundle, in a folder that stays put, since the LaunchAgent
runs it by its real path; the commands on this page assume the binary on your `PATH`; the
LaunchAgent, written and started; the Enclave, the keychain group, the store, the agent and
the socket, in one report.

Sources: the asset name and the two sidecars, `checksums.txt` and
`checksums.txt.sigstore.json` (src: https://github.com/forkcloser/taciturn/releases/tag/v0.5.0;
.release-go.yaml, `checksum` and `release`); the archive carries `Taciturn.app/Contents/…`
at its top level and no bare binary (src: `tar -tzf` on the v0.5.0 archive; README.md,
"Install"); the attestation covers every `.tar.gz` and `checksums.txt`, and its signer is the lane,
not this repository's workflow, so `gh` is told the signer, and the source ref is what
holds the archive to its tag (src: farcloser/limen
.github/workflows/limen-release-apple.yaml, the `actions/attest` step and the comment
above it;
.release-go.yaml, the comment above `signs`; docs/design.md, "Distribution", second bullet); `install` writes the
plist with the binary's real path and starts the agent (src: docs/design.md, "The socket
and the process"; internal/cli/service.go, `runInstall`); `doctor`'s checks (src:
internal/cli/service.go, `runDoctor`; usage).

**Without `gh`,** the checksums file is signed keyless by the workflow the release runs
on, and verifies with cosign against that workflow, this repository and the tag; then the
archive verifies against the file:

```bash
curl -LO https://github.com/forkcloser/taciturn/releases/download/v0.5.0/checksums.txt
curl -LO https://github.com/forkcloser/taciturn/releases/download/v0.5.0/checksums.txt.sigstore.json
cosign verify-blob --bundle checksums.txt.sigstore.json --certificate-oidc-issuer https://token.actions.githubusercontent.com --certificate-identity-regexp '^https://github\.com/farcloser/limen/\.github/workflows/limen-release-apple\.yaml@' --certificate-github-workflow-repository forkcloser/taciturn --certificate-github-workflow-ref refs/tags/v0.5.0 checksums.txt
shasum -a 256 --ignore-missing -c checksums.txt
```

(src: .release-go.yaml, `signs` and the comment above it, which gives the verify command
with the lane as a regexp identity. The certificate's identity is the lane at the limen
commit the release called, which names no repository, so the page also requires the
certificate's source repository and ref: the v0.5.0 certificate, read from
`checksums.txt.sigstore.json`.)

**Two notes under the block.** Download with `curl`, as above, not a browser: the bundle
is signed but not notarized, and a browser download carries the quarantine flag that
Gatekeeper acts on (src: docs/design.md, "Distribution", first bullet, and decision 14).
Upgrading is the same steps with the new version, then `taciturn install` again, since the
LaunchAgent names the binary's path (src: docs/design.md, "The socket and the process",
"After an upgrade to another package directory, `install` again"; README.md, "Install").

**For aqua users,** one sentence: taciturn is pinned as a `github_release` package with
GitHub artifact attestation; a registry entry is in farcloser/limen-install (src:
https://github.com/farcloser/limen-install, `limen-install`, the `forkcloser/taciturn`
registry entry with `github_artifact_attestations`).

## Compare

Three columns: OpenSSH's `ssh-agent`, Secretive, taciturn. 1Password's agent is left out:
its documentation does not state enough for every cell (no statement on destination
policy, audit log, or locked-screen behaviour at https://www.1password.dev/ssh/agent/).

| | `ssh-agent` (OpenSSH) | Secretive | taciturn |
|---|---|---|---|
| Where the key is | Loaded into the agent from a key file by `ssh-add`, or on a FIDO or PKCS#11 token (src: ssh-add(1), `-K`, `-s`, https://man.openbsd.org/ssh-add.1) | The Secure Enclave, or a smart card; "impossible to export them, by design" (src: https://github.com/maxgoedjen/secretive, README) | The Secure Enclave, or on disk encrypted to an Enclave key; the keychain item is visible only to code signed with taciturn's access group (src: docs/design.md, "Keys", F13, F14) |
| Where it may be used | Anywhere, unless the client added the key with `ssh-add -h` destination constraints; "By default, keys added by ssh-add are not destination constrained" (src: ssh-add(1), `-h`) | Anywhere the client offers it, optionally behind Touch ID or Apple Watch; the agent checks no destination: its session-bind handler is "disabled until forward enforcement is handled" (src: Secretive README; `Sources/Packages/Sources/SecretAgentKit/Agent.swift` on main) | The hosts, users and namespaces in the key's stored policy; at any other host the key is not offered (src: docs/design.md, rules 4 to 6) |
| Through a forwarded agent | Yes, unless constrained with `-h` (src: ssh-agent(1), "may be forwarded … using the -A option", https://man.openbsd.org/ssh-agent.1; ssh-add(1), `-h`) | Yes: the binding that would reveal forwarding is not processed (src: Agent.swift, same comment) | Never: on a forwarding binding every key is hidden and every signature refused (src: docs/design.md, rule 3) |
| With the screen locked | Not affected: the keys are in a process of yours, not behind the lock (no document to point at; drop the row if every cell must be tested) | No: "agent refused operation" once the screen locks, with keys set to no authentication (src: https://github.com/maxgoedjen/secretive/issues/462, open; docs/design.md, F7) | Yes, for a key created `-use locked`, until the next boot (src: docs/design.md, F7, F18; for a wrapped key, the sources under "Unattended sessions") |
| Record of use | Debug output on stderr with `-d` (src: ssh-agent(1), `-d`) | A notification per use (src: Secretive README, "notifies you whenever your keys are accessed") | One audit line per request, allowed or refused, with the process, key, host and rule (src: docs/design.md, "The audit log") |

## Footer

taciturn is MIT (src: forkcloser/taciturn LICENSE); this site is CC BY-SA 4.0 (src: LICENSE); https://github.com/forkcloser/taciturn. (The Designer's.)

## Metadata

- `<title>`: taciturn
- `<meta name="description">` and `og:description`: An ssh-agent for keys held by the
  Mac's Secure Enclave, or encrypted to it, with a per-key policy and an audit log, for
  unattended sessions. (src: README.md, first paragraph)
