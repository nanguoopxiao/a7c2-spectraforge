# make-a7c2-great-again

这是为索尼 α7C II（A7C2，型号 ILCE-7CM2）开发的机内视频扩展，当前基于索尼固件 **2.01**。V10 的目标是让同一台相机在广角、细节和慢动作之间有更多选择。

This project extends the video modes of the Sony α7C II (A7C2, model ILCE-7CM2) on firmware **2.01**. V10 includes full-frame 4K60 from a 3.5K readout, oversampled HD, 3:2 Open Gate, 5.8K oversampling to 4K50, and 3.2K recording at 100p.

## 视频模式 / Video modes

| 制式 / System | 模式 / Mode | 机内记录 / Recorded output |
| --- | --- | --- |
| NTSC | 全幅视角 4K60，3.5K 读出后上采样 | 3840 × 2160 · 59.94p |
| NTSC | 全幅 1080p60，3.5K 超采样 | 1920 × 1080 · 59.94p |
| NTSC | 全幅 H.265 4K30 | 3840 × 2160 · 29.97p |
| NTSC | 3.5K Open Gate，3:2 构图 | 3456 × 2304 · 59.94p |
| PAL | 5.8K 超采 4K50，5760 × 3240 源读出 | 3840 × 2160 · 50p |
| PAL | 3.2K100p 慢动作 | 3168 × 1782 · 100p |

全幅视角 4K60 适合需要保留广角的镜头。5.8K 超采 4K50 的视角稍窄，但在开发机的同机位对照中，等比例画面里的细小文字更容易分辨。3.2K100p 素材放在 25p 时间线上可以四倍慢放。

## 开发进展 / Project status

截至 2026 年 12 月 9 日，开发机已录得 3456 × 2304 的 59.94p Open Gate 视频和 3168 × 1782 的 100p 素材。最近一轮 V10 实测确认了冷启动后六个菜单项正常加载、从普通 HD50 首次进入并退出 5.8K50，以及 3.2K100p 模式关机重开后回到 HD50。

面向用户的安装工具仍在开发中。计划由机主自行获取索尼官方 2.01 固件，在自己的电脑上生成更新包。

**Development preview, 9 December 2026.** Open Gate at 59.94p and 3.2K at 100p have been recorded on the development camera. A public installer is in development. The intended workflow is to build the update locally using the owner's copy of Sony's official 2.01 firmware.
