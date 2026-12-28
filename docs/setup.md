# 第一次安装与生成环境

## 下载哪个文件

[直接下载 Windows x64 安装包](https://github.com/xie-wb/AnimeFlow/releases/download/v12.29/Director-12.29-Win-x64.zip)，或在 [12.29 预发布页](https://github.com/xie-wb/AnimeFlow/releases/tag/v12.29) 的 Assets 里找 **Director-12.29-Win-x64.zip**。GitHub 自带的 Source code 和绿色 Code 按钮下载的是文档快照。Windows 11 x64 安装程序在上面的独立 ZIP 里。

此版本为未签名的预览版。核对发布账号和文件名，遵循系统安全提示。如需协助配置云端，可联系发布视频的作者。请在自己的电脑上完成登录和身份核验，切勿向他人发送 SSH 密码、私钥或会话文件。请先备份已有工程和作品，避免覆盖现用环境。

1. 在下载目录打开 PowerShell，执行下面的只读命令，把输出与发布页或 [SHA256SUMS.txt](../SHA256SUMS.txt) 中 ZIP 对应的那行逐字符比对。文件不一致时停止使用。
2. 右键 ZIP → 全部解压。在解压后的 链接版导演台软件-12.29 文件夹里，核对 EXE 的 SHA-256。文件哈希用于检查内容，无法代替发布者签名。
3. 确认来源后再运行安装程序，优先用默认路径。若自选，请使用较短的目录。应用里显示的版本号是 0.4.9，交付编号为 12.29。
4. 选好作品与缓存位置，打开左下角「本地服务状态」。只想试豆包工作时，直接看 [连接教程](doubao.md)。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Director-12.29-Win-x64.zip'
```

在解压出的目录中核对 EXE。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\链接版导演台-0.4.9-x64-安装包.exe'
```

哈希命令可参见 [Microsoft 的 Get-FileHash 文档](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-7.5)。

## 先选一条路径

| 想做什么 | 需要什么 | 第一个要检查的地方 |
| --- | --- | --- |
| 让豆包读草稿或查队列 | 正在运行的 链接版导演台、支持本机执行的豆包电脑版 | 同一 Windows 用户，工作任务选「本地电脑」 |
| 本机生成 H3 视频 | 适配的硬件、ComfyUI、节点和模型 | 本地服务状态 → 本机 ComfyUI |
| 使用已就绪的 AutoDL | 自己的实例、兼容执行服务、模型、Windows SSH 客户端 | 本地服务状态 → 云端算力 · AutoDL |
| 使用图片、声音、音乐、2K | 所选功能对应的环境和模型 | 先在相应工作台检查，再按需配置 |

连接与查询无须再装 Node.js、Python 或 Codex。安装包里没有 ComfyUI、模型权重或云端算力。[模型清单](models.md) 列出具体版本和上游文件页。

## 本机已有 ComfyUI

1. 点击「本机 ComfyUI → 运行目录设置」。填写 **含 main.py 的内层 ComfyUI 目录** 和启动这份服务所用的 Python。把地址和端口对准运行中的那一份。
2. 如果使用 Windows 便携版，目录通常分别为 `ComfyUI_windows_portable\ComfyUI` 和 `ComfyUI_windows_portable\python_embeded\python.exe`。还没有环境时，先读 [ComfyUI 官方中文安装说明](https://docs.comfy.org/zh/installation/comfyui_portable_windows)，按硬件选择版本。保留可用旧环境。
3. 在「H3 组件模型」选含 `diffusion_models`、`text_encoders`、`vae` 的模型根目录。其他工作台根据提示重新定位、完整核验并应用。若提示需要重开，等任务结束后正常退出再打开。
4. 回「视频工作台 → 本机生成」，检查连接、节点和模型，选择检测到的模型，再检查本次实际输入。只有端口可访问仍可能缺节点或模型。

## 已有云端环境

在 Windows「设置」中搜索可选功能，确认已安装 **OpenSSH 客户端**。可参阅 [Microsoft 的 OpenSSH 说明](https://learn.microsoft.com/zh-cn/windows-server/administration/openssh/openssh_install_firstuse)。只连接自己的云端主机，无需为了此操作启用本机 SSH 服务器。

在软件内输入自己的连接信息，通过实例控制台核对主机身份。分别检查 H3 或 SeedVR2 的环境和准备清单。已核实的文件可复用。进入对应工作台，确认是你选择的实例和模型后再决定是否上传。实例运行、存储、传输和生成可能计费，结束时核对云端状态。不要在公开讨论或聊天中提供凭据、会话文件和私有路径。

## 如果卡住了

- **三项服务没有全 ready**　回到本地服务状态，重新检查，确认后台程序已启动。停用后重开连接并复制最新用法。
- **豆包无法执行本机命令**　核对同机、同用户、任务类型和账号权限。不为连接关闭 Windows 安全设置。
- **界面显示模型为空**　核对当前目标是本机还是云端，再看节点、文件名和模型根目录。选择实际识别到的型号。
- **查不到刚输入的提示词**　先在视频工作台选择「保存全部本机草稿」，再读草稿，检查是否为同一用户和当前工作区。
- **提交状态不确定**　先查队列和作品，确认上一次是否已受理。别重复提交。

[连接教程](doubao.md) · [五个工作台](workbenches.md) · [组件说明](components.md) · [返回首页](../README.md)
