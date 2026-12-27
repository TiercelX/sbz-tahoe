# Sound Blaster Z on macOS Tahoe

Creative Sound Blaster Z（CA0132）的 Tahoe 驱动归档。基于 [chris1111/IOAudioHDA](https://github.com/chris1111/IOAudioHDA)，包含源码补丁和 [实测版 kext](https://github.com/TiercelX/sbz-tahoe/releases/tag/tahoe-sbz-1)。

## 实测范围

- macOS Tahoe 26.7.5（25G450），Intel x86_64，OpenCore 1.0.8。PCI ID `1102:0012`，子系统 `1102:0010`，Codec `0x11020011`。
- 模拟 Line Out 和耳机口均已确认出声。可在 macOS 的声音输出列表切换两路，驱动提供双声道 PCM。
- Line Out 可选 192 kHz。补丁会按 DAC 报告的能力显示 44.1、88.2、96、176.4 和 192 kHz，48 kHz 为基础模式。实测卡未显示 176.4 kHz，耳机口省略 176.4 和 192 kHz。
- 实测曾出现音频中断，切换采样率后恢复。Core Audio 曾在 192 kHz 记录 I/O overload，可先用 96 kHz 测试。
- Stereo Direct、5.1 和第四个 3.5 mm 口的独立立体声输出尚未实现。ZxR、录音、S/PDIF 和睡眠唤醒未验证。

## 安装

1. 解压 Release 中的 `IOAudioHDA-SBZ-Tahoe-tested.zip`，将 `IOAudioHDA.kext` 放到测试 EFI 的 `EFI/OC/Kexts/`。
2. 在 OpenCore 的 `Kernel → Add` 添加已启用的条目，`Arch` 为 `x86_64`、`BundlePath` 为 `IOAudioHDA.kext`、`ExecutablePath` 为 `Contents/MacOS/IOAudioHDA`、`PlistPath` 为 `Contents/Info.plist`、`MinKernel` 为 `25.0.0`。若 `SimpleHDA.kext` 被用于这张 SBZ，停用它对应的条目。若曾给这张卡注入测试用的 `layout-id`，移除该注入。
3. 用与当前 OpenCore 版本匹配的 `ocvalidate` 检查配置。从测试 EFI 启动后，在「音频 MIDI 设置」查看输出格式，在「系统设置 → 声音」切换 Line Out 和耳机。

## 从源码构建

使用带 Kernel.framework 头文件和 `libkmod` 的 macOS SDK。补丁已在 macOS 26.5 SDK 上构建验证。以下命令从本归档仓库的根目录执行。

```sh
git clone https://github.com/chris1111/IOAudioHDA.git upstream-ioaudiohda
git -C upstream-ioaudiohda checkout da0b41cdd75831e91045fde73206511fadf05643
git -C upstream-ioaudiohda apply ../ioaudiohda-sbz.patch
CI=1 ./upstream-ioaudiohda/build.tool
```

输出位于 `upstream-ioaudiohda/Build/IOAudioHDA.kext`。归档的实测版取自已部署的 EFI。重建版与实测版的 `Info.plist` 及 `__TEXT,__text` 一致，Mach-O UUID 与整个文件的校验值会随构建变化。

## 来源与许可证

- IOAudioHDA 上游驱动及本补丁按 GPL v3 分发，许可证见 [LICENSE](LICENSE)。
- SBZ 板级初始化与 GPIO 参考 Linux ALSA 的 [CA0132 驱动](https://github.com/torvalds/linux/blob/master/sound/hda/codecs/ca0132.c)，该文件以 GPL-2.0-or-later 发布。
- 上游内嵌的 Apple IOAudioFamily 源码适用 APSL 2.0。具体许可和版权声明见 [上游对应提交](https://github.com/chris1111/IOAudioHDA/tree/da0b41cdd75831e91045fde73206511fadf05643)。
