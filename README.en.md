[简体中文](README.md) · [Recording settings](docs/modes.md) · [Test notes](docs/validation.md) · [Report a bug](https://github.com/nanguoopxiao/a7c2-spectraforge/issues)

![SpectraForge](assets/cover.svg)

# SpectraForge · In-camera video extensions for the Sony α7C II

**[Download the v0.11 closed beta](https://github.com/nanguoopxiao/a7c2-spectraforge/releases/tag/v0.11)** · Under Assets, select the file ending in `B02-QQ.zip`. **Join QQ group `733421889` for free and check the pinned announcement for the ZIP password.**

**What changed in v0.11?** This update fixes stabilization, focus frames and live view during focus magnification in 3:2 Open Gate. It also removes duplicate entries from Sony’s File Format menu and simplifies menu loading at startup. All four NTSC modes remain available.

**[Install or upgrade to v0.11](docs/install.en.md)** · The same tool supports a first installation on stock 2.01 and an upgrade from [v0.1 B01](https://github.com/nanguoopxiao/a7c2-spectraforge/releases/tag/v0.1) once the installer verifies the installed files. If you already have v0.11 B02, you can skip this update.

**[What’s new in v0.12](https://github.com/nanguoopxiao/a7c2-spectraforge/releases/tag/v0.12-preview)** · The 13 changes include profile recall after a normal power cycle for three modes, autofocus fixes and differential upgrades. Release notes only. No v0.12 installer is attached.

> **Why is the ZIP password shared through QQ?** Bugs in the closed beta can cause the camera to freeze or stop recording. Sharing the password in the group gives testers a chance to review known issues before installing. We can also alert testers to new risks and collect feedback there.
>
> **When the public beta begins**, you’ll be able to download the tool directly from [GitHub Releases](https://github.com/nanguoopxiao/a7c2-spectraforge/releases) without joining a group or entering a ZIP password.

[All releases and update notes](https://github.com/nanguoopxiao/a7c2-spectraforge/releases) · [Join Discord](https://discord.gg/xV2ZpTyDsh)

**Camera** Sony α7C II (ILCE-7CM2) · **Firmware baseline** 2.01 · **Desktop app** Windows 10/11 x64

The software is free to use. The core source code is private.

## v0.11 · Four NTSC modes, 23 recording options

Each column specifies a codec, chroma sampling and bit depth. Each number is a selectable bitrate in Mbps. A dash means the combination is unavailable.

| Mode and recorded file | H.264<br>4:2:0 8-bit | H.264<br>4:2:2 10-bit | H.265<br>4:2:0 10-bit | H.265<br>4:2:2 10-bit |
| :--- | :---: | :---: | :---: | :---: |
| **Full-frame 4K60**<br>3840 × 2160 · 59.94p | 150 | 200 | 150, 75, 45 | 200, 100 |
| **3.5K oversampled 1080p60**<br>1920 × 1080 · 59.94p | 50, 25 | 50 | — | — |
| **Full-frame H.265 4K30**<br>3840 × 2160 · 29.97p | — | — | 100, 50, 30 | 140, 70, 42 |
| **3:2 Open Gate**<br>3456 × 2304 · 59.94p | 150 | 200 | 150, 75, 45 | 200, 100 |

For example, 3.5K oversampled 1080p60 has two **50 Mbps** options. H.264 4:2:0 records in 8-bit, while H.264 4:2:2 records in 10-bit.

## v0.2 · Two new PAL modes, 14 additional recording options

v0.2 will offer **6 modes and 37 recording options** in total. Select PAL for the two modes below or NTSC for the four modes above. Bitrates are in Mbps.

| Mode and recorded file | H.264<br>4:2:0 8-bit | H.264<br>4:2:2 10-bit | H.265<br>4:2:0 10-bit | H.265<br>4:2:2 10-bit |
| :--- | :---: | :---: | :---: | :---: |
| **5.8K oversampled 4K50**<br>3840 × 2160 · 50p | 150 | 200 | 150, 75, 45 | 200, 100 |
| **3.2K100p**<br>3168 × 1782 · 100p | 100 | — | 200, 100, 60 | 280, 140, 84 |

All seven 5.8K oversampled 4K50 settings have produced short clips across several development builds. Long recording sessions remain unverified. In 3.2K100p, one second of action plays for four seconds when conformed to 25p.

[CMOS timing for 5.8K50 and 3.2K100 (in Chinese)](docs/notes/cmos-timing.md) covers line and frame timing, blanking and ADC precision, with a Python calculator.

> **Beta notice**　This unofficial beta may freeze or behave unexpectedly, so [read the beta notes](docs/beta.md) and proceed at your own risk.

## Two ways to record UHD

At the same camera position, focal length and stabilization setting, **SpectraForge full-frame 4K60 matches the recorded field of view of Sony’s full-frame 4K30**. Sony’s stock 4K50 and 4K60 use an [APS-C / Super 35mm field of view](https://helpguide.sony.net/ilc/2360/v1/en/contents/0404M_angle_of_view.html).

- **Full-frame 4K60** upscales a roughly 3.5K-wide readout to UHD. It keeps the full width of the scene when you have no room to step back.
- **5.8K oversampled 4K50** downsamples a 5760 × 3240 readout to UHD. Its **nominal 1.22× crop** gives you a wider view than stock 4K50.

![Full-frame 4K30 and full-frame 4K60 share the framing on the left. The dashed orange box shows the 5.8K window, shown at a nominal 1.22× crop on the right.](assets/4k-framing.svg)

The dashed box shows how much of the full sensor width the 5.8K window covers. It spans 5,760 of 7,008 active pixels, or about 82%. Both modes record 3840 × 2160 files.

## One take, two edits

Open Gate records a **3456 × 2304** frame. A landscape crop keeps the full width, so you can move it up or down to adjust headroom. A portrait crop keeps the full height, so you can slide it left or right to follow a subject.

![A 3:2 original, a 16:9 landscape crop in orange and a 9:16 portrait crop in green. The boat and sun stay the same size in all three views.](assets/open-gate.svg)

All three views use the same scale. With both crops centered, the orange frame trims 180 pixels from each of the top and bottom edges, leaving **3456&nbsp;×&nbsp;1944**. The green frame trims 1080 pixels from each side, leaving **1296&nbsp;×&nbsp;2304**, enough to deliver 1080 × 1920 without upscaling.

## Credits

The desktop app uses USB adapter code from an early version of [a7c2-tools](https://github.com/QAQLeonard/a7c2-tools), USB communication code from [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) and [libwdi](https://github.com/pbatard/libwdi) for Windows driver preparation.

Maintained by [@nanguoopxiao](https://github.com/nanguoopxiao). This project has no affiliation with Sony.

## Support the project

**We can shoot the same test clip over and over. You may only get one chance to capture a moment that matters to you.**

It’s a thrill to see a new mode record its first clip. Most of the work comes afterward. Does the camera remember your settings when you turn it back on? When you switch from video to stills, does a half-press of the shutter still bring your subject into focus?

We spend hours studying the firmware and debugging the code behind those everyday actions. After each fix, we pick up the camera and run through the whole sequence again. Testing experimental firmware on our own camera also means risking damage and costly repairs.

If SpectraForge has helped you capture even one shot you’d never want to lose, all those test takes were worth it. Your support helps cover AI token costs for development, hands-on testing and camera repairs so we can keep improving SpectraForge.

**The software is free. Donations are optional and have no effect on feature access.** Click a QR code to enlarge it.

<table>
  <tr>
    <td align="center"><a href="assets/support/wechat.png"><img src="assets/support/wechat.png" alt="WeChat Pay QR code" width="200"></a><br><strong>WeChat Pay</strong></td>
    <td align="center"><a href="assets/support/alipay.png"><img src="assets/support/alipay.png" alt="Alipay QR code" width="200"></a><br><strong>Alipay</strong></td>
    <td align="center"><a href="assets/support/usdt-bsc.png"><img src="assets/support/usdt-bsc.png" alt="USDT deposit address on BNB Smart Chain" width="200"></a><br><strong>USDT · BEP20</strong></td>
  </tr>
</table>

**USDT deposit address** · **BNB Smart Chain (BSC / BEP20) only.** Check the asset, network and full address before sending.

```
0xbb874c3fa15554467ffeb593ce54b5d719550622
```
