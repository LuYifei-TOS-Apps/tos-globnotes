# globnotes for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open globnotes from the TOS desktop or visit `http://<NAS IP>:19341` on your trusted network. Complete the setup wizard with password protection. Create a Markdown note inside a folder and use search to find it.

On the volume selected at installation, the `notes` folder under `/Volume<N>/DockerAppData/globnotes/` contains Markdown files and attachments. The `state` folder holds access settings, branding, plugin settings and the search index. Stop globnotes before copying both folders. Preserve their ownership when restoring and keep a backup before uninstalling with **Delete data**.

globnotes and its icon are provided under the upstream GNU LGPL v3 license. [Upstream documentation and source](https://github.com/alexindigo/globnotes/tree/v2.6.1) · [License](LICENSE) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

在安装了 Docker Engine 的 TOS 7 上选择对应 NAS 架构的安装包。从 TOS 桌面打开 globnotes，或通过可信网络访问 `http://<NAS IP>:19341`。在首次设置向导中启用密码保护。登录后可以在文件夹里创建 Markdown 笔记并搜索内容。

安装卷上 `/Volume<N>/DockerAppData/globnotes/` 下的 `notes` 保存笔记和附件，`state` 保存访问设置、外观、插件设置及搜索索引。请先停用应用再备份两个目录，恢复时保留文件属主。在选择 **删除数据** 卸载前，请保存备份。

globnotes 及图标采用上游 GNU LGPL v3 许可证。[上游文档及源代码](https://github.com/alexindigo/globnotes/tree/v2.6.1) · [许可证](LICENSE) · [隐私政策](PRIVACY.md)
