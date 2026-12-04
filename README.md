# KISTEL

KISTEL is a free Windows asset manager and AI workspace. Browse your existing project folders, preview images, videos, and 3D models, and connect your own AI models to help organize your assets.

[**Download RC10 for Windows**](https://github.com/GallopingBonobo/KISTEL-Releases/releases/tag/v1.0.0-rc.10) · [Setup guide](#install-and-run) · [简体中文](README.zh-CN.md)

![KISTEL asset library with image and model previews](images/asset-library.jpg)

## What you can do

- Search by filename, filter by type, and tag assets in your existing folders.
- Save manual versions and recover earlier versions as separate copies.
- Connect an OpenAI-compatible chat model. With tool calling, the AI Assistant can find files and propose tags or batch renames for you to review.
- Generate images in Infinite Canvas with a configured provider or ComfyUI. Bring videos made with external services in Web Workspace back into your library.

## Install and run

1. On the RC10 release page, open **Assets** and download `KISTEL-1.0.0-rc.10-win-x64.zip`.
2. Extract the entire archive to a separate folder, then run `KISTEL.exe`. The .NET 10 Desktop Runtime is included.
3. In the asset list, choose **Open Existing Asset Folder…** to open your library.

The desktop interface supports English and Simplified Chinese. See `UserGuide.en.txt` inside the ZIP for setup and preview requirements. To verify a download, compare its SHA-256 with the value on the release page.

## Optional Unreal Engine bridge

Send supported files from KISTEL to Unreal Editor and use KISTEL Asset Bridge to import them into your project. The RC10 bridge is a separate ZIP for Unreal Editor 5.8.4 on Windows x64, BuildId `55116800`. Its README covers setup and installation.

## License and feedback

KISTEL is free to use, including in commercial projects, under the included software license. [License](LICENSE.txt)

To report a problem, open **Help → About and Feedback…** in KISTEL and copy the version and system information. Include the steps, expected result, and actual result. Use sample files and remove private paths and credentials from public reports. [Issues](https://github.com/GallopingBonobo/KISTEL-Releases/issues) · [Privacy](PRIVACY.md)

## Support

Enter $0 to download KISTEL for free, or choose an amount to support further development. [Support KISTEL on Gumroad](https://wangyu14.gumroad.com/l/kistel)

Developed by [G. Bonobo](https://github.com/GallopingBonobo).
