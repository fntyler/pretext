# pretext

 [ ] install and configure `flameshot`

## Setup Environment

Install ansible and go.

```sh
mkdir -vp ~/do && cd ~/do
curl https://raw.githubusercontent.com/fntyler/pretext/main/setup-env.sh | sh
```

## Usage Guide

```sh
$ cd ~/do/pretext
$ ansible-playbook playbooks/base.yml
$ ansible-playbook playbooks/xdg.yml
$ ansible-playbook playbooks/browser.yml
$ ansible-playbook playbooks/neovim.yml --ask-become-pass
$ ansible-playbook playbooks/repo.yml
# any other playbooks
```

```mermaid
flowchart TD
    A[base.yml] --> B[xdg.yml]
    A[base.yml] --> C[browser.yml]
    A[base.yml] --> D[neovim.yml]
    A[base.yml] --> E[repo.yml]
```
