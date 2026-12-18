# yt-dlp-douyin

> 为 YTDLnis 准备的 yt-dlp 抖音修复版  
> 基于 yt-dlp 2026.12.12，合入上游补丁 [PR #17826](https://github.com/yt-dlp/yt-dlp/pull/17826)

在 YTDLnis 里下载抖音视频时，可能会遇到：

```text
ERROR: [Douyin] ... Fresh cookies (not necessarily logged in) are needed
```

即使添加了抖音 cookies 也不行。原因是 yt-dlp 的抖音提取器缺少抖音现在要求的 `x-secsdk-web-signature` 签名，详情请求会被拒绝（`403 Blocked by ArgusSecurityPlugin Uifid Not Found`）。这个构建合入了上游修复 PR，补上了签名，**不需要 cookies** 就能下载抖音视频。

## 版本信息

| 项目 | 内容 |
| --- | --- |
| 基础版本 | yt-dlp 2026.12.12 |
| 补丁 | [PR #17826](https://github.com/yt-dlp/yt-dlp/pull/17826) |
| 本构建版本 | 2026.12.12.1 |
| 适用 | YTDLnis 自定义 fork |

截至 2026-12-18，该 PR 尚未合并进 yt-dlp 主分支，因此这里先以自定义构建的方式提供。

## 在 YTDLnis 中安装

1. 打开 YTDLnis，进入 **更多 → 设置 → Updating → yt-dlp**。
2. 点击 **自定义 fork**，新建一个源：
   - 标题：`Douyin Fix`
   - 仓库：`你的用户名/yt-dlp-douyin`
3. 选中刚建的源，点 **立即检查**。
4. 版本显示 `2026.12.12.1` 后，粘贴抖音分享链接即可下载。

更新时会提示从非官方仓库更新 / unofficial build，这是正常的。

## Release 附件

| 文件名 | 作用 |
| --- | --- |
| `yt-dlp` | 修复后的 yt-dlp 程序（zipapp，无扩展名） |
| `_update_spec` | yt-dlp 自更新说明 |
| `SHA2-256SUMS` | 校验值 |

这三个附件需要保持原名。校验：

```bash
sha256sum -c SHA2-256SUMS
```

## 常见问题

**需要给 YTDLnis 添加抖音 cookies 吗？**  
不需要。抖音报错的关键是缺少签名，不是缺少登录 cookies。

**为什么版本号是 2026.12.12.1？**  
yt-dlp 自更新会比较版本号，把版本抬高，YTDLnis 才会认为有更新可以安装。

**以后想恢复官方版怎么办？**  
等官方把修复合并进 yt-dlp 正式版后，把 YTDLnis 的更新通道切回 Stable 或 Nightly 即可。

**上游更新后这个仓库要做什么？**  
需要基于新版 yt-dlp 重新合入补丁、提高版本号，并发布新的 Release。

## 致谢

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) 及所有贡献者
- [PR #17826](https://github.com/yt-dlp/yt-dlp/pull/17826) 的作者 [@viking1304](https://github.com/viking1304)（签名算法研究来自 [@Evil0ctal](https://github.com/Evil0ctal)）
- [YTDLnis](https://github.com/deniscerri/ytdlnis)

## License

底层 yt-dlp 以 Unlicense 发布。本仓库仅分发修改后的构建产物。
