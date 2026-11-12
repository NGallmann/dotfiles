# Dotfiles

Personal dotfiles managed with [chezmoi](https://www.chezmoi.io/). The repo
contains shell configuration, scripts, Git/SSH/editor configuration, encrypted
private config, and a small Ansible bootstrap for package setup.

> Looking for shared team setup? That lives in the team dotfiles repository.

## Supported Systems

- Debian-based Linux on `x86_64`
- macOS on Apple Silicon (`arm64`)

Other systems may work for individual dotfiles, but the bootstrap playbook
explicitly supports only those two combinations.

## First Setup

Install the minimum tooling first:

- Linux: install `chezmoi` and `rbw`
- macOS: install Homebrew, then `brew install chezmoi rbw`

The dotfiles checkout lives at `~/git/private/github.com/NGallmann/dotfiles`.
That GitHub owner is a private checkout. Do not run `chezmoi init` without
`--source`. Without it, chezmoi clones into `~/.local/share/chezmoi`.

`git-mgmt` is installed by the first apply. Use it when it is already on
`PATH`. Otherwise chezmoi clones into the same directory. Put the age identity
in place first so `--apply` can decrypt private files.

```bash
url=https://github.com/NGallmann/dotfiles.git
if command -v git-mgmt >/dev/null 2>&1; then
  dest="$(git-mgmt clone "$url")"
else
  dest="$HOME/git/private/github.com/NGallmann/dotfiles"
fi
chezmoi init --source="$dest" --apply NGallmann/dotfiles
```

## Encryption

Private files are stored as age-encrypted `*.age` files. Chezmoi needs an age
identity key at:

```text
$HOME/.config/chezmoi/age_identity_key.txt
```

One common workflow is to retrieve that key from your password manager with
`rbw`, write it to the path above, and lock down permissions:

```bash
mkdir -p "$HOME/.config/chezmoi"
rbw login
rbw get "<entry-name-or-id>" --raw | jq -r '.data.password' > "$HOME/.config/chezmoi/age_identity_key.txt"
chmod 600 "$HOME/.config/chezmoi/age_identity_key.txt"
```

Do not commit decrypted secrets. Decrypted helper files in this repo keep the
`encrypted_` prefix, insert `_decrypted` before the extension, and are ignored
by Git.

## Decrypted Symlinks

Encrypted files have local decrypted companions that point to the real target in
`$HOME`. For example:

```text
dot_zshrc.d/encrypted_05_work.zsh.age
dot_zshrc.d/encrypted_05_work_decrypted.zsh -> $HOME/.zshrc.d/05_work.zsh
```

This makes sensitive files easy to edit while keeping plaintext out of the
repository. When changing a decrypted target, re-encrypt it intentionally with
the `chezmoi add --encrypt ...` command shown in the file, if the file format can
carry comments.

## Bootstrap With Ansible

After chezmoi applies files, `run_onchange_exec_ansible.sh.tmpl` runs when the
bootstrap files change. It installs or verifies Ansible dependencies, installs
Galaxy requirements from:

```text
~/.config/bootstrap/requirements.yaml
```

and then runs:

```bash
ansible-playbook "$HOME/.config/bootstrap/main.yaml"
```

On Linux it uses `apt-get` for the initial Ansible install and asks for become
permissions. On macOS it expects Homebrew to already exist.

The playbook in `dot_config/bootstrap/` installs common CLI tools, shell
utilities, editor tooling, and platform-specific packages.

## Pi

Chezmoi does not store Pi settings, models, or extensions. Those belong to the
pi-setup checkout.

The bootstrap installs Pi with the official managed installer when that install
is missing or invalid. A healthy install is left alone, because `pi update`
owns upgrades and pins dependencies with `npm ci --ignore-scripts`. A global
`npm install` is not used: it does not pin transitive dependencies.

An encrypted URL tells apply where to clone pi-setup. The bootstrap clones it
with `git-mgmt clone`, so the checkout uses the git-mgmt tree.
`~/.local/bin/pi` points at that checkout's `scripts/pi`, and the shell keeps
it ahead of `~/.pi/agent/bin`. The wrapper executes the managed launcher, so
`pi update` and `pi update --extensions` still reach Pi.

## NVIDIA OpenShell

Sandboxes on this client run as libkrun microVMs. Upstream publishes **no apt
repository**: the only Linux artifacts are standalone `.deb` files on GitHub
Releases, so `apt upgrade` never updates OpenShell. The version is pinned in
`dot_config/bootstrap/install.yaml` and bumped by hand.

| Item | Value |
|------|-------|
| Source | `https://github.com/NVIDIA/OpenShell/releases` |
| Pinned version | **0.1.8** (`install.yaml`, `openshell_version`) |
| Package digest | `sha256:b3339527…f25a656b1` (same file, `openshell_deb_sha256`) |
| Gateway config | chezmoi: `dot_config/openshell/gateway.toml` (VM driver, sizing) |
| Runtime env | chezmoi: `dot_config/openshell/gateway.env` (telemetry off) |

Bump deliberately: read the release notes, then update *both* the version and
the digest from that release's `openshell-checksums-sha256.txt` in the same
commit. Nothing polls GitHub, so a stale pin stays until the next edit.

```bash
curl -sL https://github.com/NVIDIA/OpenShell/releases/download/v<ver>/openshell-checksums-sha256.txt \
  | grep amd64.deb
```

Gotchas:

- The microVM driver is never auto-detected (autodetect is Kubernetes, Podman,
  Docker), so `compute_driver = "vm"` must stay pinned in `gateway.toml`.
- Sandboxes need `/dev/kvm`. The bootstrap adds the user to `kvm` and enables
  linger, but the user manager only sees the new group after a fresh login.
- The first `sandbox create` builds the bootstrap rootfs and is slow; image
  export for `sandbox create --from` goes through the Podman socket that the
  bootstrap enables.
- Gateway TLS is auto-generated local mTLS under `~/.local/state/openshell/tls`.
  Delete that directory and restart the unit to rotate it.

```bash
systemctl --user status openshell-gateway
journalctl --user -u openshell-gateway -f
openshell-gateway config preflight --path ~/.config/openshell/gateway.toml
```

## Useful Commands

Inspect pending changes:

```bash
git status --short --ignored
git diff
```

Apply dotfiles:

```bash
chezmoi apply
```

Edit a managed file:

```bash
chezmoi edit <target-path>
```

Re-encrypt a changed private file:

```bash
chezmoi add --encrypt <target-path>
```

Install and run pre-commit checks:

```bash
pre-commit install
pre-commit run --all-files
```

## Safety Notes

- Keep secrets, personal data, employer names, internal hosts, tokens,
  certificates, and private keys out of plaintext Git history.
- Decrypted symlinks must stay ignored and must never be committed.
- Avoid adding machine-local or work-specific values to unencrypted files.
- Review `git status --short --ignored` before committing.
