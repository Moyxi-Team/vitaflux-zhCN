# vitaflux 简体中文版（汉化分支）

本仓库是 [originalflava/vitaflux](https://github.com/originalflava/vitaflux) 的**简体中文汉化分支（fork）**，只把界面文字翻成中文，色温曲线、色调混合、背光调节、时间表调度等实现与参数全部保持上游原样，没有改动任何功能逻辑。

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/originalflava/vitaflux |
| 汉化分支 | `zh-CN`（本仓库默认分支） |
| 对应上游版本 | v0.0.5（基线提交 `06880a7`） |
| 成品下载 | 本仓库 Releases 中的 `vitaflux-0.0.5-zhCN.zip` |
| 适用机型 | PS Vita 2000（LCD）实测通过；PS Vita 1000（OLED）上游标注可用，未在本汉化版实测 |

## 汉化范围

| 文件 | 内容 |
|---|---|
| `src/settings_menu.h` | 系统设置页全部文本：分类名、总开关、模式、色温、色调、夜间背光、越暖越暗、自定义时间表、开启/关闭时间、过渡时长，以及每一项的说明文字（由下方生成脚本产生，共 245 个中文字符） |
| `tools/gen_settings_xml.py` | 设置页文本的生成源，同步汉化；另外把输出编码固定为 UTF-8。原脚本依赖系统默认编码，在 Windows 上会写出 GBK，PS Vita 端读取设置菜单时会显示乱码 |
| `src/nl_core.c` | 快捷菜单与状态提示文本 11 处 |
| `src/vitaflux.c` | 快捷菜单滑块标签（强度、色调）2 处 |

与原版的差异**只有文本**。以下内容一个字都没动：黑体曲线与色温档位、色调混合算法、夜间背光映射、暗淡曲线、调度与过渡逻辑、`/CONFIG/VITAFLUX/` 下的配置键名与默认值、所有 `.yml` 中的模块导入与权限声明。

## 安装

1. 备份 `ur0:tai/config.txt`（若存在 `ux0:tai/config.txt`，那么生效的是它）。
2. 把压缩包中 `ur0` 目录里的文件按原路径复制到 PS Vita：
   - `ur0:tai/vitaflux.skprx`
   - `ur0:tai/vitaflux_settings.suprx`
   - `ur0:QuickMenuReborn/vitaflux.suprx`
3. 在 `config.txt` 的对应段落中加入下面几行（务必合并进已有段落，不要新建第二个 `*KERNEL` 或 `*NPXS10015`）：

```
*KERNEL
ur0:tai/vitaflux.skprx

*NPXS10015
ur0:tai/vitaflux_settings.suprx
```

4. 重启，之后在「设定 → 声音与显示 → vitaflux（夜间护眼）」调整，长按 PS 键可在快捷菜单里直接开关与调滑块。

前置条件：HENkaku/Enso + taiHEN，已安装 QuickMenuReborn V2.5。不要与其他色温类插件（VitaBrightEX、VitaDisplayCalibration 色彩配置）同时运行。

## 编译

需要 VitaSDK、CMake ≥ 3.15 与 Ninja：

```
set VITASDK=C:\vitasdk
cmake -S src -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
ninja -C build
```

产物为 `build/vitaflux.skprx`、`build/vitaflux.suprx`、`build/vitaflux_settings.suprx`。

注意两点上游脚本在 Windows 上会卡住的地方：
- `vita-libs-gen` 生成的 stub 库需要 `make`。Windows 环境没有 `make` 时，可自行用 `arm-vita-eabi-as`（`--defsym GEN_WEAK_EXPORTS=0/1`）汇编 3 个 `.S`，再用 `arm-vita-eabi-ar` 打成 `libVitaFluxKernel_stub.a` 与 `libVitaFluxKernel_stub_weak.a`。
- `vfstub` 复制步骤用 `sh`，Windows 下需改用 PowerShell/cmd 等价命令把 stub 库复制到 `build/vfstub/`。

设置页文本改动后，先运行 `python tools/gen_settings_xml.py` 重新生成 `src/settings_menu.h`，再编译；不要手改生成文件。

## 成品文件在哪

编译好的文件在 **Releases → `v0.0.5-zhCN`**：

- `vitaflux-0.0.5-zhCN.zip`：推荐，解压后含中文 `INSTALL.txt`、`LICENSE`、`汉化说明.md` 与完整 `ur0` 目录结构
- `vitaflux.skprx`、`vitaflux_settings.suprx`、`vitaflux.suprx`：单文件版本，方便直接覆盖

三个模块的用途：`vitaflux.skprx` 为内核模块（引导段 `*KERNEL`），`vitaflux_settings.suprx` 提供设置页（`*NPXS10015`），`vitaflux.suprx` 为快捷菜单插件（放 `ur0:QuickMenuReborn/`）。

源码即本仓库 `zh-CN` 分支；修改文本后运行 `python tools/gen_settings_xml.py` 重新生成设置页头文件，再按上文编译即可，成品不入库（上游 `.gitignore` 已忽略 `build/`、`dist/`）。

## 许可与致谢

代码与许可沿用上游（见 `LICENSE`）。汉化仅覆盖界面文本，版权归原作者 [originalflava](https://github.com/originalflava) 所有。问题反馈：与原版功能相关的问题请提交到上游仓库；汉化文本、乱码、翻译用词问题请提交到本仓库。
