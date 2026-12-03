# KISTEL

[简体中文](README.md)

KISTEL is an asset manager and AI workspace for Windows. Browse your existing project folders, preview images, video, and 3D assets, and use chat to find and organize files with your own AI models.

## What you can do

- Search by filename, filter by type, and tag assets in your existing folders.
- Save manual versions and recover earlier versions as separate copies.
- Connect an OpenAI-compatible chat model. With tool calling, the AI Assistant can find files and propose tags or batch renames for you to review.
- Generate images in Infinite Canvas with a configured provider or ComfyUI. Bring videos made with external services in Web Workspace back into your library.

![KISTEL asset library](images/library.png)

## Unreal Engine integration

Select supported assets in your KISTEL library and send them to Unreal Editor. Use the KISTEL Asset Bridge to import them into your configured project. The bridge is installed separately and must match your Unreal Editor build. Support for more game engines is planned.

## Download

The Windows x64 portable build is in testing. Public ZIP downloads and their SHA-256 checksums will be posted under Releases. [GitHub Releases](https://github.com/GallopingBonobo/KISTEL-Releases/releases)

1. Extract the entire ZIP to a separate folder.
2. Run `KISTEL.exe`. The .NET 10 Desktop Runtime is included.
3. In the asset list, choose **Open Existing Asset Folder…** and start with a copy of a small project folder.

The desktop interface offers English and Simplified Chinese. See `UserGuide.en.txt` inside the ZIP for setup and preview requirements.

## License and feedback

KISTEL is free to use, including in commercial projects, under the included software license. [License](LICENSE.txt)

To report a problem, open **Help → About and Feedback…** in KISTEL and copy the version and system information. Include the steps, expected result, and actual result. Use sample files and remove private paths and credentials from public reports. [Issues](https://github.com/GallopingBonobo/KISTEL-Releases/issues) · [Privacy](PRIVACY.md)

## Support

Support is optional. A Gumroad link will be listed here once it is available.

Developed by [G. Bonobo](https://github.com/GallopingBonobo).
