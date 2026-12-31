# Docker Sandboxes: Short Notes

> Run AI agents in an isolated microVM instead of directly on your machine.

## What is it?

A Docker Sandbox is a lightweight virtual machine (**microVM**) for AI agents. Each one has its own Linux kernel, Docker Engine and network controls. You manage it with the `sbx` CLI. Docker Desktop is not required.

## Container vs. Sandbox

| Point | Docker container | Docker Sandbox |
|---|---|---|
| Kernel | Shares the Docker host's kernel | Has its own kernel |
| Docker Engine | Uses the host's engine | Has a private engine |
| Isolation | Process level | Virtual machine level |
| Best for | Applications and services | AI agents that run commands and edit files |

Containers are still relevant. Sandboxes solve a different problem.

## Requirements and install

**macOS** (Sonoma 14+, Apple silicon)

```bash
brew trust docker/tap
brew install docker/tap/sbx
```

**Windows 11** (x86-64, with Windows Hypervisor Platform enabled)

```powershell
winget install -h Docker.sbx
```

**Ubuntu 24.04+** (with KVM)

```bash
curl -fsSL https://get.docker.com | sudo REPO_ONLY=1 sh
sudo apt install docker-sbx
sudo usermod -aG kvm $USER   # then log out and back in
```

Local sandboxes need hardware virtualization, so an ordinary cloud VM without KVM (for example an EC2 `t3` instance) will not work.

## Basic commands

```bash
sbx version
sbx login

mkdir demo-sandbox && cd demo-sandbox
sbx create --name my-first-sandbox shell .   # create
sbx run --name my-first-sandbox              # start and attach
sbx ls                                       # list
sbx exec -it my-first-sandbox bash           # open a shell
sbx stop my-first-sandbox                    # stop
sbx rm my-first-sandbox                      # delete

sbx run claude                               # run Claude Code in a sandbox
```

Check the difference yourself: run `uname -a` in a container and in a sandbox.

## Files and secrets (important)

- By default the folder you pass (such as `.`) is shared **read-write**. The agent **can read `.env` files** inside it.
- `--clone` stops the agent writing to your original repo, but it **can still read** untracked and ignored files, including `.env`.
- Keep secrets outside the shared folder and store them with `sbx secret set`. A proxy on the host adds the real key to matching requests, so the agent does not see it.

```bash
sbx secret set -g anthropic
```

The proxy does **not** automatically find and hide keys in your `.env` file. In the demo project, `.env` is missing inside the sandbox because the launch script copies only selected files into a temporary workspace.

## Demo project

Repo: [docker-sandbox-agent-lab](https://github.com/LondheShubham153/docker-sandbox-agent-lab). An AI agent updates a task board from inside a sandbox. It needs an NVIDIA API key.

```bash
git clone https://github.com/LondheShubham153/docker-sandbox-agent-lab.git
cd docker-sandbox-agent-lab
sbx login
sbx policy init balanced   # fresh install only
# create .env with: NVIDIA_API_KEY=your_key_here
bash scripts/run-taskboard.sh --app
```

Then open `http://127.0.0.1:8090/`. The repo also includes a GitHub Actions workflow.

## References

- [Install Docker Sandboxes](https://docs.docker.com/sandboxes-cli/install/)
- [Isolation layers](https://docs.docker.com/sandboxes/security/isolation/)
- [Workspaces and files](https://docs.docker.com/sandboxes/workspaces/)

*Based on a TrainWithShubham video on Docker Sandboxes, checked against Docker's documentation (December 2026).*
