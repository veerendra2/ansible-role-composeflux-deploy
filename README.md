# ansible-role-composeflux-deploy

[![Lint](https://github.com/veerendra2/ansible-role-composeflux-deploy/actions/workflows/lint.yml/badge.svg)](https://github.com/veerendra2/ansible-role-composeflux-deploy/actions/workflows/lint.yml)
[![Release](https://github.com/veerendra2/ansible-role-composeflux-deploy/actions/workflows/release.yml/badge.svg)](https://github.com/veerendra2/ansible-role-composeflux-deploy/actions/workflows/release.yml)
[![Ansible Galaxy](https://img.shields.io/badge/Ansible%20Galaxy-composeflux__deploy-blue)](https://galaxy.ansible.com/ui/standalone/roles/veerendra2/composeflux_deploy/)
[![GitHub stars](https://img.shields.io/github/stars/veerendra2/ansible-role-composeflux-deploy)](https://github.com/veerendra2/ansible-role-composeflux-deploy/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/veerendra2/ansible-role-composeflux-deploy)](https://github.com/veerendra2/ansible-role-composeflux-deploy/issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/veerendra2/ansible-role-composeflux-deploy)](https://github.com/veerendra2/ansible-role-composeflux-deploy/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Ansible role to deploy [ComposeFlux](https://github.com/veerendra2/composeflux) — a GitOps continuous deployment tool for Docker Compose.

## Requirements

- Docker with Compose plugin installed on target hosts
- Debian/Ubuntu target OS
- [`community.docker`](https://galaxy.ansible.com/community/docker) collection:

```bash
ansible-galaxy collection install -r requirements.yml
```

## Role Variables

See [defaults/main.yml](./defaults/main.yml) for all variables.

`composeflux_apply_force` (default `false`) adds `--force` to the `--tags apply` one-shot task.
`composeflux_resource_prune_interval` controls periodic pruning only; `--tags prune` runs one **Resource Prune** on demand.

### Renamed variables

This release renames several role variables and the ComposeFlux environment variables they emit. Update playbooks and use a ComposeFlux image that supports the new environment variable names.

| Old role variable               | New role variable                       | Emitted environment variable change          |
| ------------------------------- | --------------------------------------- | -------------------------------------------- |
| `composeflux_git_interval`      | `composeflux_git_poll_interval`         | `GIT_INTERVAL` → `GIT_POLL_INTERVAL`         |
| `composeflux_config_file`       | `composeflux_stack_config_file`         | `CONFIG_FILE` → `STACK_CONFIG_FILE`          |
| `composeflux_prune_interval`    | `composeflux_resource_prune_interval`   | `PRUNE_INTERVAL` → `RESOURCE_PRUNE_INTERVAL` |
| `composeflux_version`           | `composeflux_image_tag`                 | —                                            |
| `composeflux_deploy_path`       | `composeflux_install_path`              | —                                            |

## Example Usage

```yaml
- hosts: servers
  become: true
  roles:
    - role: veerendra2.composeflux_deploy
      vars:
        # Required
        composeflux_git_repo_url: "git@github.com:user/infra-repo.git"
        composeflux_stack_path: "servers/myhost"

        # SSH key — required to clone the repo; pick one
        composeflux_ssh_key_local_path: "~/.ssh/composeflux_deploy"
        # composeflux_ssh_key_secret_ref: "SSH_PRIVATE_KEY"

        # Age-encrypted secrets stored in the git repo
        composeflux_age_passphrase: "{{ vault_age_passphrase }}"

        # Infisical remote secrets
        # composeflux_infisical_client_id: "{{ vault_infisical_client_id }}"
        # composeflux_infisical_client_secret: "{{ vault_infisical_client_secret }}"
        # composeflux_infisical_environment: "prod"
        # composeflux_infisical_project_id: "project-id"

        # Force Sync for `--tags apply`: redeploy every non-suspended stack
        # regardless of Change Impact
        # composeflux_apply_force: true
```

## Self-hosted Git hosts

The ComposeFlux image only trusts `github.com` and `gitlab.com`. To clone from any other SSH host (Gitea, Forgejo, self-hosted GitLab, or a server on a non-default port), give the role the host keys:

```bash
ssh-keyscan git.example.com > ~/.ssh/composeflux_known_hosts
```

```yaml
composeflux_ssh_known_hosts_local_path: "~/.ssh/composeflux_known_hosts"
# or inline:
# composeflux_ssh_known_hosts:
#   - "git.example.com ssh-ed25519 AAAA..."
#   - "git.example.com ssh-rsa AAAA..."
```

Do not pass `-t` to `ssh-keyscan`: a single key type can fail with `knownhosts: key mismatch`, because go-git negotiates its own host key algorithm. For a non-default port, scan with `-p 2222` and use an `ssh://git@git.example.com:2222/group/repo.git` URL.

The role mounts the file at `/etc/composeflux/known_hosts` and sets `SSH_KNOWN_HOSTS=/etc/ssh/ssh_known_hosts:/etc/composeflux/known_hosts`, so the built-in GitHub/GitLab trust is kept.

Verify the host fingerprint out of band before trusting a scanned key.

## Tags

| Tag      | Behaviour                                                                                  |
| -------- | ------------------------------------------------------------------------------------------ |
| `deploy` | Templates `.env` and `compose.yml`, then deploys or updates the ComposeFlux daemon.         |
| `apply`  | Stops ComposeFlux, runs one-shot `composeflux apply` (one **Git Sync**), then starts the daemon again. |
| `prune`  | Stops ComposeFlux, runs one-shot `composeflux prune` (one **Resource Prune**), then starts the daemon again. |

Set `composeflux_apply_force: true` to pass `--force` to `apply`, performing a **Force Sync** that
redeploys every non-suspended **Stack** regardless of **Change Impact**. `prune` removes unused
Docker images, anonymous volumes, networks, and build cache; containers are never pruned.

```bash
ansible-playbook playbook.yml --tags apply
ansible-playbook playbook.yml --tags apply -e composeflux_apply_force=true
ansible-playbook playbook.yml --tags prune
```

