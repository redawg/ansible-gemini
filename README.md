# ansible-gemini

Ansible starter project with **Ansible Development Tools MCP** wired for **Gemini CLI** via Podman (Docker-compatible).

## Prerequisites

- [Gemini CLI](https://github.com/google-gemini/gemini-cli) (`npm install -g @google/gemini-cli`)
- **Podman** (this machine uses Podman; replace `podman` with `docker` in `.gemini/settings.json` if you use Docker)
- Pull the MCP image once:

```bash
podman pull ghcr.io/ansible/devtools-mcp-server:latest
```

## Gemini MCP setup

MCP is configured in [`.gemini/settings.json`](.gemini/settings.json). The server runs in a **Podman** container (Docker-compatible) and mounts this repo at `/workspace`.

**Trust this folder** so Gemini loads project MCP settings (untrusted folders disable MCP):

```bash
cd /home/r3dd2wg/ansible-gemini
# One-time: trust when prompted on first `gemini` run, or for this session:
GEMINI_CLI_TRUST_WORKSPACE=true gemini mcp list
# Or:
gemini --skip-trust mcp list
```

Verify MCP is connected (look for `✓ ansible`):

```bash
export PATH="$HOME/.nvm/versions/node/v24.16.0/bin:$PATH"   # if gemini not in PATH
cd /home/r3dd2wg/ansible-gemini
gemini mcp list
```

Start a session:

```bash
gemini
```

Example prompts:

- "What Ansible MCP tools are available?"
- "Lint the playbooks in this project"
- "Scaffold a role to install nginx"

## Run playbooks locally

```bash
ansible-playbook playbooks/site.yml
```

## Project layout

```
ansible-gemini/
├── .gemini/settings.json   # Gemini CLI + Ansible MCP (Podman)
├── ansible.cfg
├── inventory/hosts.yml
├── playbooks/site.yml
├── group_vars/all.yml
└── roles/                  # add roles here
```

## Switch to Docker

If you use Docker instead of Podman, change `"command": "podman"` to `"command": "docker"` in `.gemini/settings.json`.

## References

- [Ansible MCP server docs](https://docs.ansible.com/projects/vscode-ansible/mcp/)
- [Gemini CLI MCP docs](https://geminicli.com/docs/tools/mcp-server/)
