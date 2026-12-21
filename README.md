# Homebrew tap

这个目录保存 SayMint 的 Homebrew cask 源文件。它对应公开仓库 `tianwening/homebrew-saymint`，用户安装方式：

```bash
brew tap tianwening/saymint
brew install --cask saymint
```

## 更新步骤

1. 在 SayMint 仓库执行 `python3 Scripts/update-homebrew-cask.py`，脚本读取公开仓库 `tianwening/saymint-releases` 的最新正式版本，生成 `Cask/saymint.rb`。
2. 把 `Cask/saymint.rb` 复制到 tap 仓库的同名路径并提交。

生成内容包含版本号、下载直链、SHA-256 和清理用的 `zap` 路径，全部来自真实 Release，不要手改。

详细背景见 [Homebrew 分发方案](../docs/homebrew-plan.md)。

