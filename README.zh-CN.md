# KISTEL

[English](README.md)

KISTEL 是面向美术创作者的 Windows 素材管理和 AI 创作工作区。把已有文件夹设为素材库，就能在一个窗口搜索文件、预览支持的图片、视频和 3D 模型，并为重要修改保存历史版本。

接入兼容的大模型后，可以在 AI 助手里对话、搜索素材，并在确认后应用标签或批量改名。无限画布支持配置图像提供商或 ComfyUI 来生成图片。网页创作工作区可打开外部 AI 视频服务，并把下载结果归档到素材库。

**下载**　KISTEL 1.0.0 RC10 公开测试版已在 Gumroad 提供。下载页包含 Windows x64 桌面 ZIP 和可选 Unreal Engine 桥接插件。[在 Gumroad 下载](https://wangyu14.gumroad.com/l/kistel) · [GitHub 下载](https://github.com/GallopingBonobo/KISTEL-Releases/releases/tag/v1.0.0-rc.10) · [版本记录](CHANGELOG.md)

## Windows 桌面版

1. 拿到以 `-win-x64.zip` 结尾的桌面包后，完整解压到单独的文件夹，运行里面的 `KISTEL.exe`。包内自带 .NET 10 桌面运行时。升级时先关掉旧版，把新包解压到另一个目录。
2. 如需校验，在 PowerShell 输入 `Get-FileHash -Algorithm SHA256`，接上一个空格和带引号的 ZIP 完整路径，回车后将结果与 [RC10 发行页](https://github.com/GallopingBonobo/KISTEL-Releases/releases/tag/v1.0.0-rc.10) 中的 SHA-256 对照。
3. 3D 模型和实时材质预览需要支持 OpenGL 的显卡驱动。若软件提示缺少 Visual C++ 运行库，点击预览中的微软下载入口，安装或修复 x64 版后重新打开预览。[微软运行库下载页](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist)
4. 网页工具需要 Edge WebView2。Unreal Engine 桥接插件单独适配。中英文首次使用、升级和恢复说明在 ZIP 内的 `使用说明.txt` 和 `UserGuide.en.txt`。

## 从素材到历史版本

1. 在素材列表点击“打开已有素材文件夹…”，选择已有目录，在项目设置中确认。
2. 按文件名搜索素材，为文件添加标签。支持的图片和模型可以直接预览。
3. 把版本库设在素材库之外。修改前保存一个版本，需要找回旧文件时，将该版本恢复到独立目录。点击“打开副本文件夹”即可查看恢复结果。

![Windows 候选版的素材库入口](images/library.png)

## 导入 Unreal Engine

在 KISTEL 素材库里选中支持的素材，发送到 Unreal Editor 后通过 KISTEL Asset Bridge 导入已配置的项目。桥接插件需单独安装，并与 Unreal Editor 的构建版本匹配。后续计划支持更多游戏引擎。

## 使用许可与赞助

个人和工作室可以免费使用 KISTEL，包括在商业项目中使用和销售自己有权销售的作品。出售 KISTEL 原版、修改版，或将其自有代码并入其他软件后销售，须取得书面许可。在 Gumroad 输入 $0 可免费下载，也可以自选金额支持后续开发。[在 Gumroad 支持 KISTEL](https://wangyu14.gumroad.com/l/kistel) · [软件许可](LICENSE.txt)

## 反馈

请在本仓库的 **Issues → New issue** 选择“问题反馈”。在软件中打开“帮助 → 关于与反馈…”，复制版本与系统信息，再写下“做了什么、期待看到什么、实际看到什么”。公开提交前请遮盖路径、邮箱、密钥和客户素材。[隐私说明](PRIVACY.md)

KISTEL 由 [G. Bonobo](https://github.com/GallopingBonobo) 开发。
