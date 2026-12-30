# KINE Bridge 插件目录

这里提供 Windows 桌面应用的快捷键配置。KINE Bridge 在用户打开在线商店并检查更新时读取 [index.json](index.json)。安装前可查看配置内容，保存后生效。

| 配置包 | 应用 |
| --- | --- |
| [Adobe 创意工具](kine-adobe.json) | Photoshop、Illustrator、Premiere Pro、After Effects、InDesign、Acrobat |
| [Microsoft Office](kine-office.json) | Word、Excel、PowerPoint、经典 Outlook、OneNote、Access |

这些是非官方快捷键预设。请先检查应用版本、输入法、快捷键自定义和当前焦点。安装后默认保留数字输入，使用圆盘调用动作。可以在应用规则中选择宏模式。

## 格式

每个包是 UTF-8 JSON，仅包含应用名、进程名、键位名称和快捷键。目录记录版本和文件 SHA-256。先发布包文件，再更新索引。更新需增加整数版本号。不要提交个人配置、固件、可执行文件或凭据。
