# SDK-MiniGame-WX

BlackEngine 可选独立包（Unity UPM 风格可选 Package，非引擎内置源码）。
对应宏 `SDK_MINIGAME_WX`，由 BlackEngine 的 `tools/sdk-macros.ps1` 在启用该宏时按需暂存/编译/打包；禁用时不进入任何产物。
适用平台：`wechat`，官方包名 `SDK-MiniGame-WX`。

## 与本仓关系

从 BlackEngine 仓库根目录执行 `pwsh -NoProfile -File ./tools/be.ps1 sdk status` 查看兄弟目录状态，
需要维护时执行 `pwsh -NoProfile -File ./tools/be.ps1 sdk ensure SDK_MINIGAME_WX` 克隆官方仓库。
本包不写入游戏工程凭据，不自动上传，不执行未受信脚本；运行时未提供宿主桥时所有操作返回明确 `unsupported: SDK bridge not bound`。

## 验证

```powershell
. ./scripts/guard.ps1
Invoke-BeProcess (Get-Wang) @('check','src/Lib.wang','--ownership') 180
```
