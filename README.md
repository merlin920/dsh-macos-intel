# DSH · macOS Intel 构建

手动编译 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的 Intel Mac 桌面版。这个仓库只保存[构建工作流](.github/workflows/build-macos-intel.yml)，不维护上游源码副本。产物是非官方自用构建，不会发布到 GitHub Releases。

## 运行

1. 将本仓库文件推送到 GitHub 仓库的默认分支，保留 `.github/workflows/` 目录，确保已启用 GitHub Actions。无需配置 Apple 证书、个人访问令牌或 API Key。
2. 打开 **Actions → Build DSH · macOS Intel → Run workflow**，选择默认分支，再按下表选择上游版本。首次建议使用 `latest`。
3. 任务成功后，在本次运行的 **Artifacts** 下载 `dsh-<版本>-mac-x64-<短提交号>`，解压后得到 DMG 和 `SHA256SUMS.txt`。产物保留 14 天。

| 源码来源 | 标签输入 | 选取规则 |
| --- | --- | --- |
| `latest` | 留空 | 按发布时间选最新的 `dsh-v*` Release，包含预发布版，不含草稿 |
| `tag` | 例如 `dsh-v0.3.0-rc.4` | 构建指定标签，并核对桌面版版本号 |
| `master` | 留空 | 构建上游主分支当前提交，可能与已发布版本不同 |

默认缓存 pnpm 依赖，排查安装问题时可取消缓存再运行。每次构建限时 180 分钟；私有仓库运行前请确认 macOS Runner 的可用额度。工作流只支持手动触发，不会因推送自动运行。

## 验证与安装

在 Mac 终端进入解压目录，运行：

```sh
shasum -a 256 -c SHA256SUMS.txt
```

确认输出为 `OK`，并将摘要与该次 Actions 运行摘要中的 SHA-256 比对。运行摘要还会列出实际源码提交和应用声明的最低 macOS 版本。`macos-26-intel` 是编译机版本，不代表最低支持系统。

打开 DMG，将应用拖到“应用程序”。首次打开可能需要在“系统设置 → 隐私与安全性”里确认。建议在目标 Intel Mac 上实际启动并检查版本；CI 中的架构校验和运行时冒烟检查不能替代目标系统上的安装测试。

## 构建范围

工作流按上游 `packageManager` 安装 pnpm，执行 `pnpm install --frozen-lockfile`，再用 `pnpm run package:desktop:mac:x64:unsigned` 依次预检和打包。上游脚本负责本地编译、原生模块和运行时冒烟检查。工作流还会校验并只读挂载 DMG，检查主程序、Electron、内置 Node、命令行辅助程序和桌面原生模块是否包含 `x86_64`。

按[上游本地打包说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/desktop/packaging/README.zh.md#local-macos-dmg-without-release-signing)，应用使用 ad-hoc 签名，DMG 未签名，未经过 Apple 公证，不含自动更新和 Computer Use helper。旧标签如缺少对应打包脚本，请换用较新标签。
