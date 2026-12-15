# VideoProd Studio

Windows x64 分集视频制作工作台。这里提供官方安装包、文件校验和与版本说明。

**[主站下载最新版](https://ximoai.cn/VideoProd/updates)**　·　[校验清单](https://ximoai.cn/VideoProd/updates/SHA256SUMS.txt)　·　[GitHub 备用下载](https://github.com/chenlinning/VideoProd-Studio-Releases/releases/latest)　·　[查看所有版本](https://github.com/chenlinning/VideoProd-Studio-Releases/releases)

## 安装与更新

1. 主站链接直接下载最新版安装包。也可在 GitHub 发行页的 Assets 中下载 `VideoProd-Studio-Setup-版本号.exe` 和 `SHA256SUMS.txt`。页面自动生成的 Source code 压缩包不能用于安装。
2. 安装包暂未进行 Windows 代码签名。请在下载目录用 PowerShell 计算文件的 SHA-256，确认与同版校验清单一致后再运行。核对主站下载的文件时运行

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath .\VideoProd-Studio-Setup.exe
   ```

3. 更新前保存工作、等待生成任务结束并退出软件。请备份整个作品目录，包括隐藏的 `.vpk` 文件夹。安装软件不会自动升级作品。
4. 1.0.3 起，软件优先从 ximoai.cn 检查和下载更新，主站不可用时改用 GitHub。1.0.2 公开版可通过“设置 → 关于”从 GitHub 获取本次更新。旧内部版用户或无法连接 GitHub 时，请从主站手动安装一次。

## 版本与资源

- 本仓库只用于分发，不包含工作台的开发仓库及提交历史。
- 日常项目管理在本地进行。生图、生视频与参考图上传需另行配置相应服务，可能产生费用。
- 随包第三方组件的声明、许可与构建信息位于安装目录及 `resources/notices`。FFmpeg 和 FFprobe 使用 [Gyan 8.1.2 Essentials 构建](https://github.com/GyanD/codexffmpeg/releases/tag/8.1.2)，对应 [FFmpeg 源码版本](https://github.com/FFmpeg/FFmpeg/tree/38b88335f99e76ed89ff3c93f877fdefce736c13)。构建配置见 `resources/notices/ffmpeg/README.txt`。
