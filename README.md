<div align="center">

# 📚 Koodo Reader to Obsidian Sync

<!-- 语言切换导航栏 -->
<p>
    <a href="#-english"><b>English</b></a> &nbsp;|&nbsp; 
    <a href="#-简体中文"><b>简体中文</b></a>
</p>

</div>

---

<!-- 英文区域 -->
<div id="-english"></div>

## 🇬🇧 English

A lightweight plugin for **Koodo Reader** that seamlessly syncs your book highlights to your **Obsidian** vault.

> **Note:** This plugin utilizes Koodo Reader's "Translation" interface as a workaround to push data to Obsidian via HTTP requests.

### ✨ Features

- **Auto-Create Book Notes**: Automatically creates a markdown file in your `Books/` folder based on the book title.
- **Timestamped Highlights**: Saves quotes with the precise date and time.
- **China Standard Time (UTC+8)**: Time is pre-configured to CST.
- **Clean Formatting**: Uses standard Markdown blockquotes (`>`) for highlights.

### 🛠️ Prerequisites

Before using this plugin, ensure you have:

1.  **Obsidian** installed.
2.  **[Local REST API](https://github.com/coddingtonbear/obsidian-local-rest-api)** plugin installed and enabled in Obsidian.
3.  A folder named **`Books`** created in the root of your Obsidian vault.

### ⚙️ Configuration

1.  **Obsidian Settings**:
    *   Go to Local REST API settings.
    *   Ensure the port is set to **`27123`**.
    *   Copy your **API Key**.

2.  **Koodo Reader Settings**:
    *   Import the plugin JSON.
    *   Click the ⚙️ icon on the plugin.
    *   Paste your **API Key**.

### 🚀 Usage

1.  Open a book in Koodo Reader.
2.  Select the text you want to highlight.
3.  Click the **Translate** icon (文/A).
4.  Select **"Obsidian Sync"** from the list.
5.  Check your Obsidian `Books` folder for the saved highlight!

### ⚠️ Important Notes

*   **No Comments**: Due to Koodo Reader's software limitations, this plugin only supports sending the selected text (quote), not user comments.
*   **Modifying the Script**:
    *   The script logic is hashed (SHA256) for security.
    *   **Do not modify** the script (e.g., changing the timezone from China Time) unless you know how to recalculate the `scriptSHA256`. Any mismatch will cause the plugin to fail.

<div align="right">
    <a href="#-koodo-reader-to-obsidian-sync">Back to Top ⬆️</a>
</div>

---

<!-- 中文区域 -->
<div id="-简体中文"></div>

## 🇨🇳 简体中文

这是一个为 **Koodo Reader** 阅读器开发的插件，可以将你在阅读时的精彩摘录，一键同步到你的 **Obsidian** 笔记库中。

> **原理说明**：本插件利用了 Koodo Reader 的“翻译”接口功能，通过 HTTP 请求将数据发送至 Obsidian。

### ✨ 主要功能

- **自动归档**：根据当前书籍名称，自动在 Obsidian 的 `Books/` 目录下创建或追加同名 Markdown 文件。
- **纯净格式**：使用 Markdown 引用块 (`>`) 格式保存摘录。
- **时间记录**：自动记录摘录时间，已预设为 **中国标准时间 (UTC+8)**。
- **无需手动操作**：选中文字，点击即存。

### 🛠️ 前置要求

在使用本插件前，请确保你已完成以下准备：

1.  已安装 **Obsidian**。
2.  在 Obsidian 中安装并启用了 **[Local REST API](https://github.com/coddingtonbear/obsidian-local-rest-api)** 插件。
3.  在 Obsidian 仓库根目录下手动新建了一个名为 **`Books`** 的文件夹（注意首字母大写）。

### ⚙️ 安装与配置

#### 第一步：Obsidian 设置
1.  打开 Obsidian 设置 -> 第三方插件 -> Local REST API。
2.  确保 **Port (端口)** 设置为 `27123`。
3.  复制 **API Key**。

#### 第二步：Koodo Reader 设置
1.  下载/复制本插件的 JSON 代码。
2.  在 Koodo Reader 插件管理界面导入插件。
3.  点击插件旁边的设置图标 (⚙️)。
4.  将刚才复制的 **API Key** 填入配置框。

### 🚀 如何使用

1.  在 Koodo Reader 中打开一本书。
2.  选中你想要摘录的文字。
3.  点击弹出菜单中的 **翻译图标 (文/A)**。
4.  在下拉列表中选择本插件。
5.  如果显示 "OK" 或 "Saved"，去 Obsidian 的 `Books` 文件夹看看吧！

### ⚠️ 注意事项 (Advanced)

*   **无法同步笔记/评论**：受限于 Koodo Reader 的接口限制，目前只能同步“选中的原文”，无法同步你自己写的评论。
*   **关于修改代码**：
    *   为了通过安全校验，JSON 文件中包含一个 `scriptSHA256` 字段。
    *   **请勿随意修改 script 内容**（例如修改时间格式或端口）。
    *   如果你必须修改代码（比如想改成其他时区），**必须重新计算代码的 SHA256 哈希值**并更新到 JSON 中，否则插件将无法运行。

<div align="right">
    <a href="#-koodo-reader-to-obsidian-sync">回到顶部 ⬆️</a>
</div>