# VideoProd Studio

Windows x64 分集视频制作工作台。这里提供官方安装包、文件校验和与版本说明。

**[下载最新正式版](https://github.com/chenlinning/VideoProd-Studio-Releases/releases/latest)**　·　[查看所有版本](https://github.com/chenlinning/VideoProd-Studio-Releases/releases)

## 安装与更新

1. 在发行页的 Assets 中下载 `VideoProd-Studio-Setup-版本号.exe` 和 `SHA256SUMS.txt`。页面自动生成的 Source code 压缩包不能用于安装。
2. 安装包暂未签名。请在下载目录用 PowerShell 计算文件的 SHA-256，确认与同版校验清单一致后再运行。例如，核对 1.0.2 的命令为

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath .\VideoProd-Studio-Setup-1.0.2.exe
   ```

3. 更新前保存工作、等待生成任务结束并退出软件。请备份整个作品目录，包括隐藏的 `.vpk` 文件夹。安装软件不会自动升级作品。
4. 公开版可在“设置 → 关于”检查更新，无需登录 GitHub。旧内部版用户请先从此页面手动安装一次公开版。若网络暂时无法连接 GitHub，可在其他网络下载校验后离线安装。

## 版本与资源

- 本仓库只用于分发，不包含工作台的开发仓库及提交历史。
- 日常项目管理在本地进行。生图、生视频与参考图上传需另行配置相应服务，可能产生费用。
- 随包第三方组件的声明、许可与构建信息位于安装目录及 `resources/notices`。FFmpeg 和 FFprobe 使用 [Gyan 8.1.2 Essentials 构建](https://github.com/GyanD/codexffmpeg/releases/tag/8.1.2)，对应 [FFmpeg 源码版本](https://github.com/FFmpeg/FFmpeg/tree/38b88335f99e76ed89ff3c93f877fdefce736c13)。构建配置见 `resources/notices/ffmpeg/README.txt`。\n