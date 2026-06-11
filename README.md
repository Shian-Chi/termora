<div align="center">
<a href="./README.zh_TW.md">繁體中文</a> | <a href="./README.zh_CN.md">简体中文</a> | <a href="./README.de_DE.md">Deutsch</a> | <a href="./README.pt_BR.md">Português (Brasil)</a>
</div>

# Termora

> **Fork of [TermoraDev/termora](https://github.com/TermoraDev/termora)** — adds support for multiple simultaneous connections to the same host.

**Termora** is a cross-platform terminal emulator and SSH client, available on **Windows, macOS, and Linux**.

<div align="center">
  <img src="docs/readme.png" alt="Readme" />
</div>

Termora is developed using [**Kotlin/JVM**](https://kotlinlang.org/) and partially implements the [**XTerm control sequence protocol**](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html). Its long-term goal is to achieve **full platform support** (including Android, iOS, and iPadOS) via [**Kotlin Multiplatform**](https://kotlinlang.org/docs/multiplatform.html).


## 🆕 Changes in This Fork

| Feature | Upstream | This Fork |
|---------|----------|-----------|
| Multiple SSH tabs to the same host | ✅ Supported | ✅ Supported |
| Multiple SFTP panels to the same host | ❌ Redirects to existing panel | ✅ Opens a new independent panel |

**Problem solved:** Opening a second SFTP connection to a host that already has one open would silently switch to the existing panel instead of creating a new independent session. This fork removes that restriction.


## ✨ Features

- 🧬 Cross-platform support
- 🔐 Built-in key manager
- 🖼️ X11 forwarding
- 🧑‍💻 SSH-Agent integration
- 💻 System information display
- 📁 GUI-based SFTP file management
- 📊 Nvidia GPU usage monitoring
- ⚡ Quick command shortcuts
- 🔀 **Multiple simultaneous connections to the same host** *(this fork)*


## 🚀 File Transfer

- Direct transfers between server A ↔ B
- Recursive folder support
- Up to **6 concurrent transfer tasks**

<div align="center">
  <img src="docs/transfer.png" alt="Transfer" />
</div>


## 📝 File Editing

- Auto-upload after editing and saving
- Rename files and folders
- Quick deletion of large folders (`rm -rf` supported)
- Visual permission editing
- Create new files and folders

<div align="center">
  <img src="docs/transfer-edit.png" alt="Transfer Edit" />
</div>

## 💻 Hosts

- Tree-like hierarchical structure, similar to folders
- Assign tags to individual hosts
- Import hosts from other tools
- Open with the transfer tool

<div align="center">
  <img src="docs/host.png" alt="Hosts" />
</div>

## 🧩 Plugins

- 🌍 Geo: Display geolocation of hosts
- 🔄 Sync: Sync settings to Gist or WebDAV
- 🗂️ WebDAV: Connect to WebDAV storage
- 📝 Editor: Built-in SFTP file editor
- 📡 SMB: Connect to [SMB](https://en.wikipedia.org/wiki/Server_Message_Block)
- ☁️ S3: Connect to S3 object storage
- ☁️ Huawei OBS: Connect to Huawei Cloud OBS
- ☁️ Tencent COS: Connect to Tencent Cloud COS
- ☁️ Alibaba OSS: Connect to Alibaba Cloud OSS


## 📦 Download

Pre-built releases are not yet published for this fork. To run from source, see the [Development](#-development) section below.

For stable official releases, visit: [TermoraDev/termora Releases](https://github.com/TermoraDev/termora/releases/latest)


## 🛠️ Development

### Prerequisites

- **JDK 25** (auto-provisioned by Gradle via [Foojay Toolchain Resolver](https://github.com/gradle/foojay-toolchains))
- **Docker** (required for running integration tests — Testcontainers)

> **macOS with Orbstack:** Testcontainers looks for `/var/run/docker.sock` by default. Set `DOCKER_HOST` if using Orbstack:
> ```bash
> export DOCKER_HOST=unix://$HOME/.orbstack/run/docker.sock
> ```

### Build test images (first time only)

```bash
docker build -t sshd build/resources/test/sshd/
```

### Commands

```bash
# Run locally
./gradlew :run

# Full build + tests
./gradlew build

# Build without tests
./gradlew build -x test
```


## 🔗 Upstream

This project is a fork of [TermoraDev/termora](https://github.com/TermoraDev/termora).  
All original features, UI, and architecture belong to the upstream project.  
Changes in this fork are limited to the modifications listed in the [Changes](#-changes-in-this-fork) section and the [CHANGELOG](./CHANGELOG.md).


## 📄 License

This software is distributed under a dual-license model. You may choose one of the following options:

- **AGPL-3.0**: Use, distribute, and modify the software under the terms of the [AGPL-3.0](https://opensource.org/license/agpl-v3).
- **Proprietary License**: For closed-source or proprietary use, please contact the original author to obtain a commercial license.
