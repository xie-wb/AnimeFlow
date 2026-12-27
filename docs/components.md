# 版本与组件

此仓库发布 Windows 11 x64 安装包、图文教程与示例提问。应用版本为 0.4.9，分享编号为 AF11.16。程序保留原安装文件名与文件内容，当前为未签名预览版。仓库未包含 AnimeFlow 应用开发源码。

## 随包组件

安装后可在程序目录和 `resources` 中查阅原有许可与说明。以下信息来自安装包同版组件清单。

| 组件 | 版本与出处 | 随包说明或许可 |
| --- | --- | --- |
| Electron | [42.3.3](https://github.com/electron/electron/tree/v42.3.3) | `LICENSE.electron.txt`、`LICENSES.chromium.html` |
| PyAV | [18.1.0](https://github.com/PyAV-Org/PyAV) | 媒体检查模块，BSD-3-Clause，随附组件许可保留在服务目录 |
| PyInstaller | [6.21.0](https://github.com/pyinstaller/pyinstaller) | `resources/licenses/PYINSTALLER-LICENSE.txt` |
| FFmpeg | [8.1.2 essentials build，Gyan Doshi](https://www.gyan.dev/ffmpeg/builds/) | 该构建标注 GPL v3，见 `resources/media/ffmpeg/LICENSE` 及 `README.txt` |
| NSIS | [安装程序工具](https://nsis.sourceforge.io/) | `resources/licenses/NSIS-LICENSE` |

随包 FFmpeg 说明给出了 [对应 FFmpeg 源码提交](https://github.com/FFmpeg/FFmpeg/commit/38b88335f9) 和构建选项。可查看 [此提交的源码归档](https://github.com/FFmpeg/FFmpeg/archive/38b88335f9.zip)。详细组件信息请查看安装目录内的 `resources/THIRD_PARTY_NOTICES.md` 以及各组件随附文件。

## 外部环境

ComfyUI、自定义节点、模型、第三方平台及云端资源分别由其提供方管理。下载、使用及发布产出前，请按对应来源核对使用条件和费用。作品、参考图、声音和视频需有相应授权。

[安装说明](setup.md) · [模型页](models.md) · [返回首页](../README.md)
