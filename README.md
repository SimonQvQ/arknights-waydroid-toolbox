# 方舟 Waydroid 工具箱

Flutter Linux 桌面工具：整合《明日方舟》Waydroid HUD 启动器、MAA Wine 启动、Linux 定时准备，以及独立的 MuMu 接口截图兼容层。

目前是针对 **CachyOS / Niri / Waydroid / Lutris + Wine / 1280×720** 的实验性项目，尚未适配所有发行版和桌面环境。使用 MIT 许可证。

## 功能

- Gamescope + MangoApp + Weston 内嵌 Waydroid，支持 HUD 和全屏启动。
- 启动现有 Lutris 中的 Windows MAA，保留独立 Wine 前缀。
- 截图增强开关、预览、20 次接口测速、普通 ADB 回退和运行日志。
- 读取 MAA `config/gui.new.json` 的 `Timers.List`，生成用户级 systemd 定时器，并监听配置保存后自动同步。
- 每个定时可选：开始前 1 分钟发送桌面通知，任务完成后自动关闭 Waydroid 会话和 MAA。

## 关闭窗口后，定时还有效吗？

**有效。** Linux 在 MAA 定时前 5 分钟按需启动 Waydroid、连接 ADB 并启动 MAA；已有会话不会被定时准备重启。到点由 **MAA 自己** 执行其配置好的任务，工具箱不复制任务队列，也不直接调用任务执行 API。

准备阶段若发现 Waydroid 跑在错误的显示会话上（例如手动 `waydroid session start` 落在 Niri 的 `wayland-1`），会先停止该会话再通过 HUD 重新拉起 `waydroid-mangoapp`，因为 MuMu 截图接口只在 Weston 持有会话时可用，且运行中的 Android 合成器无法在 Wayland socket 之间搬迁。每次准备也会校正 MAA 连接配置里的 `Config`/`TouchMode`/`EnableBridgeConnection`——MAA 的首次引导和 MuMu 保活探测会把这些字段改坏，表现为「触控模式不可用」。正在运行的 MAA 不会被重启，改动在下次启动生效。

启用「任务完成后自动关闭」后，常驻的 `arknights-toolbox-watcher.service` 跟随 MAA 日志：出现 `BeginRun` 后一旦队列排空（`Idle: true to true (called from ProcTaskChainMsg)`），就关闭 MAA 并执行 `waydroid session stop`。手动中止的任务不会触发，避免误关。

启动的图形应用使用独立的 systemd 用户服务，定时准备结束后继续运行；HUD 启动器会回收失去 Weston 的残留 Gamescope，避免启动锁阻塞。Android 与 Wine 冷启动的短暂查询失败会自动重试。

工具箱窗口不必常驻；关闭窗口后也不会立刻重新弹出。电脑需要已登录图形桌面并保持唤醒；不自动开机或唤醒睡眠，不补跑错过的时间。MAA 的半选单次定时仍由 MAA 管理，不转换成每日重复任务。

定时单元为 `arknights-toolbox-slot-0.timer` 等，仅管理自己的 0–7 号槽位；提醒单元为 `arknights-toolbox-slot-0-remind.timer`。配置读取失败时保留已有定时器。准备失败可在日志页面查看，不能据此保证游戏任务成功完成。

## 构建和安装

构建工具：Flutter（开发时使用 3.47.7，可通过 AUR `flutter-bin` 安装）、CMake、Ninja、GTK3 开发文件、GCC、libX11、Wine/winegcc。运行需要 Python 3、Pillow、systemd 用户会话，以及已初始化的 Waydroid、Lutris、Wine；HUD 另需 Gamescope、MangoApp、Weston 和 Xwayland。

先在 Waydroid 安装游戏并确认能正常运行；x86 主机运行 ARM 游戏需要自行配置兼容翻译层。本项目不包含 Android 镜像、游戏资源、MAA、Wine 前缀、字体或 MuMu 软件。

```bash
flutter pub get
flutter analyze
flutter test
python backend/test_toolbox.py
python hud/test_lifecycle.py
flutter build linux --release

# Arch/CachyOS 本地打包（尚未发布 AUR）
python packaging/build_bundle.py
cd packaging
makepkg --noconfirm
sudo pacman -U arknights-waydroid-toolbox-bin-*.pkg.tar.zst
cd ..

# 可选：编译并安装当前用户的截图兼容层与 HUD 启动器
make -C capture
python scripts/install-integrations.py
```

集成安装器会备份被替换的当前用户文件、安装启动脚本并启用截图服务。它不会安装游戏、授权 ADB、启用定时或自动切换 MAA 连接方式。不要使用 sudo 运行此安装器。

开发运行：

```bash
ARKNIGHTS_TOOLBOX_BACKEND="$PWD/backend/toolbox.py" flutter run -d linux
```

安装后运行 `arknights-toolbox`，或从应用菜单打开「方舟 Waydroid 工具箱」。

## 首次配置

将 MAA Windows 版及官方 Windows platform-tools 放入自己的目录，并在 Lutris 中配置 MAA Wine 游戏项。根据实际情况编辑 `~/.config/arknights-toolbox/settings.json`；路径均为 Linux 绝对路径：

```json
{
  "maa_dir": "/home/YOUR_USER/.local/share/maa-wine/app",
  "wine_prefix": "/home/YOUR_USER/.local/share/lutris/prefixes/maa",
  "hud_launcher": "/home/YOUR_USER/.local/bin/arknights-waydroid-hud",
  "sdk_dir": "/home/YOUR_USER/.local/share/waydroid-mumu-capture/sdk",
  "lutris_game_id": 2,
  "lead_minutes": 5,
  "scheduler_enabled": false
}
```

其中 `lutris_game_id` 必须是你自己 MAA 项目的 ID。MAA 至少启动过一次，生成 `config/gui.new.json`。在 MAA 中设置 Windows `adb.exe` 路径和 Waydroid 实际 IP:5555，完成 Android ADB 授权。触控用 **MumuExtras**，且必须与 `Config` 保持同步（`prepare()` 会自动校正）：`Config` 为 `MuMuEmulator12` 时 `TouchMode` 才能是 `MumuExtras`；两者不一致时 MAA 会静默回落到 `AdbController`，表现为「已是点击的坐标，却什么都没发生」。MaaTouch 与 `MuMuEmulator12` 互斥，MAA 会拒绝混用。

先手动确认 HUD、MAA 和连接测试成功，再在工具箱启用截图增强及 Linux 定时。HUD 启动脚本首次启动会停止已有 Waydroid 会话以切换显示环境；定时准备检测到其他 Waydroid 显示会话时会先停止它，再通过 HUD 重新拉起 `waydroid-mangoapp`。

## 分辨率与 DPI

截图兼容层按 **1280x720** 定长读取帧（每帧 3686400 字节），MAA 的模板也是按这个尺寸截的。容器里改过 `wm size`／`wm density` 之后，抓帧会持续报「截图格式错误」，即使 adb 截图看起来完全正常。

注意物理值和覆盖值不是一回事 —— `wm size` 的 `Override size` 才是被改坏的那个：

```console
$ adb shell wm size; adb shell wm density
Physical size: 1280x720
Override size: 720x720      # ← 这行出现就说明被改过
Physical density: 180
```

恢复用 `reset` 而不是 `set` 回原值，这样连 `settings` 里的持久化项一起清掉：

```console
$ adb shell wm size reset
$ adb shell wm density reset
```

改完再确认 `Override size` 这一行**消失**（只剩 `Physical size`），并且截屏尺寸是 1280x720。`density` 的正确值是 180，不需要动。

## 启动时自动静音

游戏声音很大，而定时任务是在无人值守时跑的，所以 `toolbox.py game-start` 每次都会先把 Waydroid 的音频流静音。它按 `application.name = "Waydroid"` 匹配 `pactl` 的 sink-input，只静音这一条流，不会碰宿主上其它程序，也不会改 sink 的全局音量：

```console
$ pactl list sink-inputs | grep -A1 'Sink Input #'
Sink Input #1067
	application.name = "Waydroid"
```

找不到流时（Waydroid 还没出声）静音会被跳过并如实返回，不会报错；`pactl` 本身不可用也不会让启动失败。

## 截图兼容层的原理和范围

[`capture/`](capture/) 是独立实现，不包含 MuMu 的专有 DLL。winegcc 构建的 Winelib DLL 实现 MAA 已有的部分 MuMu SDK ABI，经当前用户专用 Unix socket 请求原生服务即时读取内层 Weston 的 X11 窗口。MAA 从自己的连接设置加载它；不替换 MAA.exe、MaaCore.dll 或修改资源文件。输入同样经这条路径，落到宿主的 `input tap`／`input swipe`／`input keyevent`。

MAA 会先按 `nx_device/<版本>/shell/sdk/` 探测 MuMu 的原生 DLL，找不到才回落到配置里的 `EmulatorPath`。日志里出现 `LoadLibrary failed ... nx_device/15.0/... err=126` 属于正常探测失败，不代表截图不可用。

### 伸手不见五指的两种输入 bug

MuMu 的输入 ABI 拆成 down / move / up 三个事件，但 **up 不带坐标**：`nemu_input_event_finger_touch_up(handle, display, contact)` 只传句柄、显示号和触点号。任何把 up 请求头里的 `width`/`height` 当成落点的实现都会把 `(0, 0)` 当成终点，于是每个点按都变成 `input swipe <x> <y> 0 0 300`——一次朝左上角的甩动，而不是点击。判断"是否拖拽"只能看有没有出现过 move 事件。

另一个坑是 down/up 必须合成一次注入。分成两条 `input motionevent DOWN` / `UP` 命令发出去时，两条命令各带自己的 downTime，系统不会把它们配成一次手势。

目前固定为本项目启动器中的单个 1280×720 Weston 窗口，不支持任意分辨率、多开或 Android 安全画面。每次请求执行新的 XGetImage，不预先生成或重复发送缓存图片。服务故障与 MAA 进程隔离，systemd 会重新探测专用 Weston。

开发机上的未修改 MAA v6.19.0 曾测得截图 8–22 ms，GUI 记录 21 ms（MumuExtras）。这是取得已呈现画面的接口耗时，**不是游戏帧率、输入总延迟，也不是其他设备的性能保证**。

## 维护与卸载

```bash
systemctl --user list-timers 'arknights-toolbox-*'
journalctl --user -u 'arknights-toolbox-*' -u waydroid-mumu-capture.service
python /usr/lib/arknights-waydroid-toolbox/toolbox.py prepare --slot 0 --dry-run
```

用户配置：`~/.config/arknights-toolbox/settings.json`。日志、截图预览、MAA 连接配置备份：`~/.local/state/arknights-toolbox/`。MAA 连接方式切换会先请求关闭 MAA，再备份配置；请在任务空闲时操作。

卸载前先在工具箱关闭 Linux 定时并切回普通 ADB 截图，然后：

```bash
systemctl --user disable --now waydroid-mumu-capture.service
sudo pacman -Rns arknights-waydroid-toolbox-bin
```

截图服务、SDK 与 HUD 是独立的用户级安装，可根据安装器输出的备份手动恢复或移除。不要在 MAA 仍引用该 SDK 时删除它。

## 来源与许可证

本项目代码采用 [MIT](LICENSE)。Flutter 等依赖保留各自许可证；构建包中包含 Flutter 的依赖许可证信息。本项目与鹰角、MAA、MuMu、Waydroid 无官方隶属关系。

- MuMu ABI 对接参考：MAA 项目的 `src/MaaCore/Controller/MumuExtras.cpp`（https://github.com/MaaAssistantArknights/MaaAssistantArknights）。
- MAA 使用文档：https://docs.maa.plus/zh-cn/manual/connection.html
- [`capture/README.md`](capture/README.md) 记录截图测试范围。

## 已知的 vendor 镜像问题

20260927 MAINLINE vendor 在开发机出现显示焦点/HWC 死锁，Android watchdog 在准备后重启框架，随后网络栈失效。症状是 Linux 准备曾成功，而 MAA 到点报连接失败。与上游 https://github.com/waydroid/waydroid/issues/2436 的阻塞栈一致；开发机只回退官方 20260428 MAINLINE vendor 进行验证，未替换 system 或删除用户数据。不要在不了解兼容性时自动回退其他设备；更新镜像前核对上游进展并备份。

启动成功仅表示当时连接正常，不表示之后 MAA 游戏任务完成。排查时要同时查看 Android watchdog/ANR、MAA 日志和 systemd 日志，并覆盖后台等待与窗口焦点切换。

## 启动后黑屏：overlay 未挂载，缺少 Houdini

游戏一启动就黑屏、没有任何弹窗时，先确认容器里到底有没有 ARM 转译层：

```console
$ python3 backend/toolbox.py overlay-health
{"houdini": true, "mount_overlays": true, "overlay_mounts": 2, ...}
```

`houdini` 为 `false` 就是这次的问题。此时 `logcat` 里是这条崩溃：

```text
UnsatisfiedLinkError: dlopen failed: ".../lib/arm64/libtersafe2.so"
is for EM_AARCH64 (183) instead of EM_X86_64 (62)
```

游戏进程是 x86_64，却加载了 arm64 的 `libtersafe2.so`。这类库只有经过 Houdini
才会被转译；`/system/lib64/libhoudini.so` 并不在 vendor 镜像里，而是由
`/var/lib/waydroid/overlay` 叠加上去。overlay 挂载失败时，Waydroid 的
`images.py` 会**静默**把 `waydroid.cfg` 里的 `mount_overlays` 改回 `False`，
之后每次启动都没有 Houdini，表现就是黑屏。

挂载失败的真正原因是上一次中断的会话留下的 overlayfs 元数据：`overlay_rw/*`
上的 `trusted.overlay.origin` 指向已失效的文件句柄（`failed to verify upper
root origin`，ESTALE），以及 `overlay_work/*` 里 `index/` 缓存的旧 inode
（`failed to verify index dir 'upper' xattr`）。清掉这两样即可恢复，**不需要**
用 `index=off` 削弱挂载：

```console
$ python3 backend/toolbox.py overlay-health   # 先看 repair_commands
$ sudo sed -i 's/^mount_overlays = False/mount_overlays = True/' /var/lib/waydroid/waydroid.cfg
$ sudo setfattr -x trusted.overlay.origin /var/lib/waydroid/overlay_rw/system
$ sudo setfattr -x trusted.overlay.uuid   /var/lib/waydroid/overlay_rw/system
$ sudo setfattr -x trusted.overlay.origin /var/lib/waydroid/overlay_rw/vendor
$ sudo setfattr -x trusted.overlay.uuid   /var/lib/waydroid/overlay_rw/vendor
$ sudo rm -rf /var/lib/waydroid/overlay_work/system /var/lib/waydroid/overlay_work/vendor
$ sudo mkdir -p /var/lib/waydroid/overlay_work/system /var/lib/waydroid/overlay_work/vendor
$ waydroid session stop && waydroid session start
```

`game-start` 现在会在启动前做这项检查，缺 Houdini 时直接报错并给出上面这些命令，
不再把故障丢成黑屏。另外，卡住的 `waydroid container start` 属于 root 进程，
普通 `kill` 无效，要用 `sudo kill -9`；它残留时会占住会话，让新启动一直停在
`Session: STOPPED`。

## 每次重启后黑屏：三个连锁故障

`game-stop` 之后连着三件事会同时发生，只看第一件会误判：

1. **overlay xattr 残留。** `trusted.overlay.origin` / `uuid` 指向已经失效的文件
   句柄，`overlay_work/*/index` 还缓存着旧 inode。下次启动 overlayfs 拒绝挂载，
   `images.py` 把 `mount_overlays` 悄悄改成 `False`，Houdini 随之消失。
2. **网桥被拆。** 会话一停 `waydroid0` 就没了。下次启动 LXC 报
   `Failed to attach veth to bridge waydroid0`，容器根本起不来。
3. **rootfs 只剩 2 项。** 系统镜像没挂回去，容器里连 `/system` 都没有。

三件事任意一件都会表现成黑屏，而且都不会报错给用户。

`game-start` 在冷启动时会先跑 `repair_overlay_metadata()` 和
`ensure_waydroid_network()`，把 1、2 清掉再拉起会话，所以正常路径不用再手动修。
仍然黑屏时按顺序自查：

```console
python3 backend/toolbox.py overlay-health   # houdini 必须是 true
ip link show waydroid0                      # 必须存在
ls /var/lib/waydroid/rootfs | wc -l         # 远多于 2
```

`overlay-health` 的判据是「host 侧有 `libhoudini.so`」且「mount 里有 overlay 行」，
两者都为真才会报 `houdini: true`——只看文件存在会把没挂上的情况误判为正常。

> 冷启动时 `overlay_mounts` 必然是 0，因为挂载只存在于运行中的会话里。所以
> `game_start()` 只在**会话已经运行**时才用 Houdini 做启动前拦截，否则会陷入
> 「没挂载 → 拒绝启动 → 永远没机会挂载」的死循环。

## Mesa 26.2.6 的 i915 dma-buf 死锁

2026-11-08 的 `mesa 26.2.5-1 → 26.2.6-1` 升级会让 `gamescope --backend sdl` 的显示链路死锁，症状是**画面永久冻结，但游戏线程仍在满速渲染**：

```console
$ grep -c unsignalled /sys/kernel/debug/dma_buf/bufinfo
13
$ grep -A1 'read fence' /sys/kernel/debug/dma_buf/bufinfo | grep gamescope
	read fence:3281:94074 gamescope-sdl[805157] 0000:00:02.0 unsignalled
$ dumpsys SurfaceFlinger --latency <component>   # 只回一行 16666666，没有帧时间戳
```

`UnityMain` 和 `UnityGfxDeviceW` 的 CPU tick 正常增长，但合成器拿不到完成的 fence，因此没有任何新帧出屏。MAA 只能反复识别同一张旧图，`cur_retry` 一路涨到 20 并空转占满 CPU —— **MAA 的高 CPU 是结果，不是原因**。杀掉 MAA 不会恢复，只有清掉 fence 才会。

判断要点：

- `unsignalled` 计数**只增不减**是死锁；在 0 到 14 之间上下波动属于正常（每帧的 fence 会正常完成）。
- `ps -eo stat,comm | grep i915_flip` 出现 `D` 状态可以佐证，但**没有 `D` 也不代表没问题**：坏 fence 可以只存在于用户态。
- 与截图兼容层无关：把 `waydroid-mumu-capture.service` 停掉后 fence 照样泄漏，`TouchMode=MaaTouch` 也照样冻结。

处置：装回 `mesa 26.2.5-1` 与 `vulkan-intel 26.2.5-1`，然后用 `toolbox.py game-start` 重建显示栈。

```console
$ sudo pacman -U --noconfirm --nodeps \
    /var/cache/pacman/pkg/mesa-3:26.2.5-1-x86_64_v3.pkg.tar.zst \
    /var/cache/pacman/pkg/vulkan-intel-3:26.2.5-1-x86_64_v3.pkg.tar.zst
```

降级后务必在 `/etc/pacman.conf` 里锁住，否则下次 `pacman -Syu` 会把 26.2.6 装回来：

```ini
IgnorePkg = mesa lib32-mesa opencl-mesa lib32-opencl-mesa vulkan-intel lib32-vulkan-intel \
            vulkan-mesa-implicit-layers lib32-vulkan-mesa-implicit-layers
```

实测对比（同一台机器、同一条 `StartUp → Fight(TL-4)` 队列，走真实 systemd 定时器）：

| 指标 | mesa 26.2.6 | mesa 26.2.5 |
| --- | --- | --- |
| 画面 | 冻结在 `mean=41.5` | 持续变化 |
| `unsignalled` fence | 13，恒定 | 0–14 波动后归零 |
| `mumu click` | 6 | 63 |
| `Failed to touch` | 0 | 0 |
| 合成器/CPU | MAA 空转 200 %+ | 5–35 % |

## 不要在容器坏掉时手工修补 lxc 配置

用 `kill -9` 清理显示栈时如果连带杀掉 `waydroid container start`，容易出现「`waydroid-container.service` 是 active，但 `lxc-ls` 为空」的假活状态。此时手工 `ip link add` 建 `waydroid0`、手工起 `dnsmasq`、手工 `mkdir /usr/lib/lxc/rootfs/dev` 都**只会把问题越弄越糟**：`waydroid-net.sh` 看到已存在的网桥不会再建，而清理分支又因为 `brif/` 为空把它删掉，于是永久失败。

正确恢复顺序：

1. 杀掉真正卡住的 `python3 /usr/bin/waydroid container start`（用 `ps` 精确匹配参数，不要用 `pkill -f`，它会匹配到自己所在的 shell）。
2. 清掉残留的 `dnsmasq`（`192.168.240.1: address already in use` 就是它）。
3. 用 **`waydroid session start`**，不要用 `container start`。会话启动才会走完整的 overlay 挂载；`container start` 只拉起容器管理进程，rootfs 会是空的（只剩 `proc/` 和 `sys/`）。
4. 用 `getprop sys.boot_completed` 等 `1`，不要相信 `adb devices` —— 容器没起来时它照样会列出一个 `offline`/幽灵条目。

### 停止也要等 HUD 退场

`waydroid session stop` 只是请容器停，真正拉起容器的是 HUD 那个 transient unit。
它不跟着退，紧接着的 `game-start` 就会撞上一个正在拆自己的旧单元：旧进程
以 `status=247` 死在半路，新单元还没走到 `Starting waydroid session` 就没了，
于是 `waydroid status` 停在 STOPPED、rootfs 只剩 `proc` 和 `sys` 两项。

`game-stop` 现在会把 HUD unit 一并停掉并等它们消失，返回值里带 `hud_stopped`。
`game-start` 开头那道等待保留，用来兜住被强行打断的停止。
