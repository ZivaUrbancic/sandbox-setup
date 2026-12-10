# AI Coding Sandbox — Ubuntu Setup

A guide to setting up Docker Sandboxes on Ubuntu as an isolated environment for AI coding agents such as OpenCode.

The goal is to let an AI coding agent work directly on local Git repositories while keeping the repositories on the host machine. Changes made inside the sandbox are immediately visible on the host.

## 1. Environment

Initial setup environment:

| Component | Configuration |
|---|---|
| Operating system | Ubuntu 26.04.1 LTS |
| Architecture | x86_64 |
| RAM | 32 GB |
| CPU | Intel |
| GPU | Intel |
| Virtualization | KVM |
| Sandbox CLI | Docker Sandboxes (`sbx`) v0.55.2 |
| AI coding agent | OpenCode (planned) |
| AI provider | Google Gemini API (planned) |

## 2. Install Docker Sandboxes

The Docker APT repository was configured using the official installation script:

```bash
sudo apt update
sudo apt install -y ca-certificates curl

curl -fsSL https://get.docker.com | sudo REPO_ONLY=1 sh
```

**Important:** The `REPO_ONLY=1` option configures the Docker repository without installing Docker Engine.

Docker Sandboxes was then installed:

```bash
sudo apt install -y docker-sbx
```

This setup uses the Docker Sandboxes CLI and does not require a separate Docker Engine installation.

Official documentation:

- [Docker Sandboxes installation](https://docs.docker.com/ai/sandboxes/install/)
- [Docker Sandboxes releases](https://github.com/docker/sbx-releases)

## 3. Configure KVM permissions

Docker Sandboxes uses lightweight virtual machines. On Linux, KVM provides hardware-assisted virtualization.

First, verify that the KVM device exists:

```bash
ls -l /dev/kvm
```

Expected output resembles:

```text
crw-rw----+ 1 root kvm 10, 232 ... /dev/kvm
```

The device belongs to the `kvm` group and grants that group read/write access.

Add the current user to the `kvm` group:

```bash
sudo usermod -aG kvm "$USER"
```

### Activate the new group membership

A new login session is required for the group membership change to take effect.

Either log out of Ubuntu and log back in, or temporarily activate the group in a new shell:

```bash
newgrp kvm
```

Verify the active groups:

```bash
groups
```

The output should include:

```text
kvm
```

The order of the groups is not important.

You can also inspect the current user and group IDs:

```bash
id
```

The KVM group can appear as either a supplementary group or the current primary group (`gid`) when using `newgrp kvm`.

## 4. Verify the Sandbox CLI

Check the installed version:

```bash
sbx version
```

Version confirmed during setup:

```text
sbx version v0.55.2
```

Log in to Docker Sandboxes:

```bash
sbx login
```

The login was completed during setup.

## 5. SSH agent forwarding configuration

SSH agent forwarding allows processes inside a sandbox to request authentication operations from an SSH agent running on the host.

The private SSH key itself is not copied into the sandbox. However, processes inside the sandbox may be able to use the forwarded agent to authenticate, so this is still a security consideration.

The intended configuration is:

- Keep SSH agent forwarding enabled globally.
- Do not force a fixed SSH agent socket path.
- Enable or disable forwarding selectively when launching individual sandbox sessions.

Check the global setting:

```bash
sbx settings get ssh.agentForwardingEnabled
```

Confirmed result:

```text
true
```

Check the configured socket path:

```bash
sbx settings get ssh.agentSocketPath
```

Confirmed result: empty.

An empty socket path allows Docker to use the `SSH_AUTH_SOCK` supplied by the client starting or joining the sandbox.

### Launch with SSH agent forwarding disabled

For sessions that do not need SSH authentication:

```bash
env -u SSH_AUTH_SOCK sbx run shell
```

Or, for OpenCode:

```bash
env -u SSH_AUTH_SOCK sbx run opencode
```

For sessions that need SSH agent forwarding, launch normally:

```bash
sbx run shell
```

This selective approach avoids disabling SSH agent forwarding globally.

## 6. Test the sandbox and host filesystem integration

A test directory was created on the host:

```bash
mkdir -p ~/sandbox-test
cd ~/sandbox-test
```

A shell sandbox was launched:

```bash
sbx run shell
```

Inside the sandbox, the following commands were executed:

```bash
pwd
touch sandbox-created-this-file.txt
```

After exiting the sandbox, the host filesystem was checked:

```bash
ls -l ~/sandbox-test/
```

The created file was visible on the host.

**Result: successful.**

This confirms that the sandbox can access the mounted working directory and that file changes made inside the sandbox are reflected on the host.

## 7. Intended architecture

The planned workflow is:

```text
Ubuntu Host
│
├── Local Git repositories
│   ├── project-a/
│   ├── project-b/
│   └── project-c/
│
├── Docker Sandboxes
│   │
│   ├── OpenCode sandbox for project-a
│   ├── OpenCode sandbox for project-b
│   └── OpenCode sandbox for project-c
│
└── Git operations
    ├── Agent can edit files
    ├── Agent can create branches
    ├── Agent can commit changes
    └── Host performs git push
```

Each project is an independent Git repository.

The sandbox should have access to the repository's working tree, including its `.git` directory, so the agent can perform local Git operations.

The agent should not need access to the host's GitHub credentials or private SSH keys.

**Important security note:** OpenCode permissions alone are not a security boundary preventing `git push`. If preventing pushes from the sandbox is a strict requirement, network access to Git hosting services must also be controlled.

## 8. Next steps

Do these in order.

1. **Store the Gemini API key securely.** Get a key from <https://aistudio.google.com/apikey> (Google AI Studio) and save it in a file, for example `~/secrets/gemini.key`. Then store it with: `sbx secret set google --command 'cat /home/you/secrets/gemini.key'` (use the absolute path to your file; the file must not be inside a bind-mounted directory). Check with `sbx secret ls`. Alternatively, run `sbx secret set google` and paste the key at the prompt.
2. **Launch OpenCode inside a Docker Sandbox.** `cd ~/my-project`, then `sbx run opencode`. In the OpenCode TUI, pick the Google provider and a Gemini model with `/models`.
3. **Verify that OpenCode can read and modify project files.** Ask OpenCode to create a file in the project (for example, create `hello.txt` with the text `hi`), then check on the host with `ls ~/my-project`. The workspace is bind-mounted, so files created in the sandbox appear in the host directory.
4. **Establish a reusable configuration for multiple independent Git repositories.** Create one folder per repository (for example `~/work/project-a`) and run `sbx run opencode` from each folder.
5. **Document the Git branching and commit workflow.** Add a short section to the project README (or a separate file): create a branch, commit your changes, push from the host.
6. **Ensure that Git pushes are performed from the host, not the sandbox.** Check the network policy with `sbx policy ls`; the default (Balanced) policy blocks git hosting. Leave it blocked if you do not want the sandbox to push. To allow GitHub, run `sbx policy allow network github.com`.
7. (Optional) **Create scripts for repeatable setup and project launch.** Create a script that cds into a project folder and runs `sbx run opencode`:

```bash
#!/bin/bash
cd "$1"
exec sbx run opencode
```

Make it executable (`chmod +x ~/bin/run-opencode.sh`) and run it with a project folder, for example `~/bin/run-opencode.sh ~/my-project`.

## 9. References

- [Docker Sandboxes documentation](https://docs.docker.com/ai/sandboxes/)
- [Docker Sandboxes installation](https://docs.docker.com/ai/sandboxes/install/)
- [OpenCode in Docker Sandboxes](https://docs.docker.com/ai/sandboxes/agents/opencode/)
- [Docker Sandboxes Git workflow](https://docs.docker.com/ai/sandboxes/workflows/git/)
- [Docker Sandboxes configuration](https://docs.docker.com/ai/sandboxes/configuration/environment-files/)
- [Docker Sandboxes releases](https://github.com/docker/sbx-releases)
