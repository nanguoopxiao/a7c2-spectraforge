<h1 align="center">make-a7c2-great-again</h1>

<p align="center">
  <strong>索尼 α7C II 机内视频扩展</strong><br>
  Full-frame 4K60 · 5.8K oversampling to 4K50 · 3.2K at 100p
</p>

<p align="center">
  ILCE-7CM2 · Sony firmware 2.01 · V10 开发预览<br>
  <a href="https://github.com/nanguoopxiao">@nanguoopxiao</a> · <a href="#english-overview">English</a>
</p>

## 两种 4K，怎么选？

想把广角镜头两侧的景物都留在画面里，用 **全幅视角 4K60**。想拍清商品标签上的小字，可以选 **5.8K 超采 4K50**。两种模式都在机内录成 UHD 4K。

```mermaid
flowchart LR
    accTitle: 全幅 4K60 和 5.8K 超采 4K50
    accDescr: 全幅 3.5K 读出上采样至 4K 59.94p，5.8K 读出超采样至 4K 50p。
    wide["全幅视角 · 3.5K 读出"] -->|"上采样 · 59.94p"| uhd["机内 4K UHD<br/>3840 × 2160"]
    detail["5.8K 读出 · 5760 × 3240"] -->|"超采样 · 50p"| uhd
```

**同机位实拍**　2026 年 11 月 20 日，我们用相同焦距、对焦和曝光拍了同一块电池。全幅 4K60 拍进了更多周边景物。把两段素材里的标签对齐到相同大小，5.8K 超采画面上小字的笔画更容易看清一些。

## 六种机内模式 / Recording modes

| 制式 / System | 拍摄模式 / Mode | 机内文件 / Recorded file |
| :--- | :--- | :--- |
| NTSC | **全幅视角 4K60** · 3.5K 读出后上采样 | 3840 × 2160 · 59.94p |
| NTSC | **全幅 1080p60** · 3.5K 超采样输出 HD | 1920 × 1080 · 59.94p |
| NTSC | **全幅 H.265 4K30** | 3840 × 2160 · 29.97p |
| NTSC | **3:2 Open Gate** · 为后期横裁或竖裁保留画面高度 | 3456 × 2304 · 59.94p |
| PAL | **5.8K 超采 4K50** · 从 5760 × 3240 缩到 UHD | 3840 × 2160 · 50p |
| PAL | **3.2K100p** · 实拍 1 秒，按 25p 可慢放 4 秒 | 3168 × 1782 · 100p |

## 开发机实拍与验证

- **2026-12-03 · Open Gate**　两段 3:2、59.94p 的 H.265 4:2:2 10-bit 素材均已逐帧解码，并在机内回放。
- **2026-12-08 · 3.2K100p**　七段短片共 3,312 帧，全部解码完成。其中一段 280 Mbps 的 H.265 4:2:2 10-bit 素材也在机内回放通过。
- **2026-12-09 · V10 冷启动**　六项菜单全部加载。从普通 HD50 首次进入 5.8K50，再退出回到 HD50。另在 3.2K100p 下关机重开，机身按预期回到 HD50。

**安装进度**　面向机主的构建工具仍在开发中。计划由使用者自行下载索尼官方 2.01 固件，在自己的电脑上生成更新包。

<a name="english-overview"></a>

## English

This project adds six in-camera video modes to the Sony α7C II (A7C2). Full-frame 4K60 keeps the wide field of view by upscaling a 3.5K readout. The 5.8K mode records a tighter UHD frame at 50p. In a matched shot of a battery label, its fine print was slightly easier to read at the same image scale.

For reframing, 3:2 Open Gate records 3456 × 2304 at 59.94p. For slow motion, the 3.2K mode captures 100 frames per second. One second of action plays for four seconds on a 25p timeline. Both formats have been recorded and played back on the development camera. A public build tool is in development so owners can generate an update on their own computer using Sony’s official 2.01 firmware.
