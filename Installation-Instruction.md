# Installation Instruction

> Use this template to document how to install **<ProjectName>** across platforms. Replace placeholders as needed.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Linux Installation](#linux-installation)
  - [Using Node Version Manager (nvm)](#using-node-version-manager-nvm)
- [macOS Installation](#macos-installation)
- [Windows Installation](#windows-installation)
- [Uninstall / Upgrade](#uninstall--upgrade)
- [Troubleshooting](#troubleshooting)
- [References](#references)

## Prerequisites
- Internet access
- Terminal access (`bash`/`sh`)
- Permissions to install software packages
- Optional: Git installed (`git --version`)

## Linux Installation

> Choose one method below. If unsure, prefer **nvm** for per-user, isolated Node installs.

### Using Node Version Manager (nvm)

> This method installs Node per-user without sudo and lets you switch Node versions easily.

1) **Install nvm**
```bash
# Replace <NVM_VERSION> with a tag like v0.39.x
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/<NVM_VERSION>/install.sh | bash
# or:
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/<NVM_VERSION>/install.sh | bash
