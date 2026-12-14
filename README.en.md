[简体中文](README.md) · [Recording settings](docs/modes.md) · [Test notes](docs/validation.md) · [Report a bug](https://github.com/nanguoopxiao/a7c2-spectraforge/issues)

![SpectraForge](assets/cover.svg)

# SpectraForge · In-camera video extensions for the Sony α7C II

**[Download the v0.1 beta](https://github.com/nanguoopxiao/a7c2-spectraforge/releases/tag/v0.1)** · This is the same installer previously shared in QQ group `733421889`. Select the asset ending in `B01-QQ.zip`. The pinned group announcement has the extraction password.

**[v0.11 preview](https://github.com/nanguoopxiao/a7c2-spectraforge/releases/tag/v0.11-preview)** · The upcoming update addresses Open Gate stabilization, focus magnification, missing focus frames and occasional greyed-out menus at startup. There is no v0.11 installer attached.

**[Install v0.1 step by step](docs/install.en.md)** · Leave the cable unplugged until the app asks you to connect.

[All releases and update notes](https://github.com/nanguoopxiao/a7c2-spectraforge/releases) · [Join Discord](https://discord.gg/xV2ZpTyDsh)

**Camera** Sony α7C II (ILCE-7CM2) · **Firmware baseline** 2.01 · **Desktop app** Windows 10/11 x64

The software is free to use. The core source code is private.

**v0.1** introduces full-frame 4K60, oversampled 1080p60, H.265 4K30 and 3:2 Open Gate.<br>
**v0.2** will keep all four and add 5.8K oversampled 4K50 and 3.2K100p.

## v0.1 · Four NTSC modes, 23 recording options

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

> **Beta notice**　This unofficial beta may freeze or behave unexpectedly, so [read the beta notes](docs/beta.md) and proceed at your own risk.

## Two ways to record UHD

The stock camera uses an APS-C / Super 35mm field of view for 4K 50p and 60p. [Sony Help Guide](https://helpguide.sony.net/ilc/2360/v1/en/contents/0404M_angle_of_view.html)

Our full-frame 4K60 mode upscales a roughly 3.5K-wide readout. The 50p mode downsamples a 5760 × 3240 input to UHD. Both produce a 3840 × 2160 file.

![Equal UHD frames. The battery label spans about 16% more pixels in the 50p frame on the right, where the two outer dots fall outside the frame.](assets/4k-framing.svg)

The markers span the width of the battery label. With the camera position and focal length fixed, the label was about **1.16× as wide** in the 50p shot as in the 60p shot. This ratio describes framing. It doesn't measure sharpness. After matching the label size, we found the fine print slightly easier to read in the 50p shot.

## One take, two edits

Open Gate records a **3456 × 2304** frame. A landscape crop keeps the full width, so you can move it up or down to adjust headroom. A portrait crop keeps the full height, so you can slide it left or right to follow a subject.

![A 3:2 original, a 16:9 landscape crop in orange and a 9:16 portrait crop in green. The boat and sun stay the same size in all three views.](assets/open-gate.svg)

All three views use the same scale. With both crops centered, the orange frame trims 180 pixels from each of the top and bottom edges, leaving **3456&nbsp;×&nbsp;1944**. The green frame trims 1080 pixels from each side, leaving **1296&nbsp;×&nbsp;2304**, enough to deliver 1080 × 1920 without upscaling.

## Credits

The desktop app uses USB adapter code from an early version of [a7c2-tools](https://github.com/QAQLeonard/a7c2-tools), USB communication code from [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) and [libwdi](https://github.com/pbatard/libwdi) for Windows driver preparation.

Maintained by [@nanguoopxiao](https://github.com/nanguoopxiao). This project has no affiliation with Sony.

## Support the project

Each new recording mode takes hours of firmware analysis, debugging and test shoots. Your support helps cover AI token costs, hands-on testing and camera repairs.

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
