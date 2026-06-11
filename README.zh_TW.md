<div align="center">
<a href="./README.md">English</a> | <a href="./README.zh_CN.md">简体中文</a> | <a href="./README.de_DE.md">Deutsch</a> | <a href="./README.pt_BR.md">Português (Brasil)</a>
</div>

# Termora

> **Fork 自 [TermoraDev/termora](https://github.com/TermoraDev/termora)** — 新增對同一主機開啟多個同時連線的支援。

**Termora** 是一款跨平台終端模擬器與 SSH 客戶端，支援 **Windows、macOS、Linux**。

<div align="center">
  <img src="docs/readme.png" alt="Readme" />
</div>

Termora 使用 [**Kotlin/JVM**](https://kotlinlang.org/) 開發，部分實作 [**XTerm 控制序列協定**](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html)。長期目標是透過 [**Kotlin Multiplatform**](https://kotlinlang.org/docs/multiplatform.html) 實現**全平台支援**，包含 Android、iOS、iPadOS。


## 🆕 此 Fork 的改動

| 功能 | 上游版本 | 此 Fork |
|------|----------|---------|
| 對同一主機開多個 SSH 分頁 | ✅ 支援 | ✅ 支援 |
| 對同一主機開多個 SFTP 面板 | ❌ 會切換到已有面板 | ✅ 開啟全新獨立面板 |

**解決的問題：** 對已有 SFTP 連線的主機再次開啟 SFTP 時，原版會直接切換到現有面板，而不是建立新的獨立連線。此 Fork 移除了這個限制。


## ✨ 功能特色

- 🧬 跨平台執行
- 🔐 內建金鑰管理器
- 🖼️ 支援 X11 轉發
- 🧑‍💻 SSH-Agent 整合
- 💻 系統資訊顯示
- 📁 圖形化 SFTP 檔案管理
- 📊 Nvidia GPU 使用率監控
- ⚡ 快捷指令支援
- 🔀 **對同一主機開啟多個同時連線** *(此 Fork 新增)*


## 🚀 檔案傳輸

- 支援 A ↔ B 伺服器間直接傳輸
- 資料夾遞迴複製
- 最多同時執行 **6 個傳輸任務**

<div align="center">
  <img src="docs/transfer.png" alt="Transfer" />
</div>


## 📝 檔案編輯

- 儲存後自動上傳修改內容
- 檔案 / 資料夾重新命名
- 快速刪除大型資料夾（支援 `rm -rf`）
- 視覺化權限編輯
- 新增檔案 / 資料夾

<div align="center">
  <img src="docs/transfer-edit.png" alt="Transfer Edit" />
</div>


## 💻 主機管理

- 類似資料夾的樹狀結構
- 為主機新增標籤
- 從其他工具匯入主機設定
- 使用傳輸工具開啟

<div align="center">
  <img src="docs/host.png" alt="Hosts" />
</div>


## 🧩 外掛

- 🌍 Geo：顯示主機地理位置
- 🔄 Sync：將設定同步至 Gist 或 WebDAV
- 🗂️ WebDAV：連接 WebDAV 儲存空間
- 📝 Editor：內建 SFTP 檔案編輯器
- 📡 SMB：連接 [SMB](https://zh.wikipedia.org/wiki/伺服器訊息區塊) 檔案共享
- ☁️ S3：連接 S3 物件儲存
- ☁️ Huawei OBS：連接華為雲物件儲存
- ☁️ Tencent COS：連接騰訊雲 COS
- ☁️ Alibaba OSS：連接阿里雲 OSS


## 📦 下載

此 Fork 尚未發布預編譯版本。如需從原始碼執行，請參考下方的[開發指南](#-開發指南)。

若需穩定的官方版本，請前往：[TermoraDev/termora Releases](https://github.com/TermoraDev/termora/releases/latest)


## 🛠️ 開發指南

### 前置需求

- **JDK 25**（Gradle 會透過 [Foojay Toolchain Resolver](https://github.com/gradle/foojay-toolchains) 自動下載）
- **Docker**（執行整合測試需要，使用 Testcontainers）

> **macOS 使用 Orbstack 的注意事項：** Testcontainers 預設尋找 `/var/run/docker.sock`，使用 Orbstack 時請設定 `DOCKER_HOST`：
> ```bash
> export DOCKER_HOST=unix://$HOME/.orbstack/run/docker.sock
> ```

### 初次使用：建立測試用 Docker Image

```bash
docker build -t sshd build/resources/test/sshd/
```

### 常用指令

```bash
# 本機執行
./gradlew :run

# 完整建置（含測試）
./gradlew build

# 建置（略過測試）
./gradlew build -x test
```


## 🔗 上游專案

本專案 Fork 自 [TermoraDev/termora](https://github.com/TermoraDev/termora)。  
所有原始功能、UI 及架構均屬上游專案。  
此 Fork 的修改僅限於[改動說明](#-此-fork-的改動)與 [CHANGELOG](./CHANGELOG.md) 中列出的內容。


## 📄 授權條款

本軟體採用雙重授權模式，您可以選擇：

- **AGPL-3.0**：依照 [AGPL 條款](https://opensource.org/license/agpl-v3) 自由使用、修改、發布。
- **專有授權**：如需閉源或商業用途，請聯絡原始作者取得商業授權。
