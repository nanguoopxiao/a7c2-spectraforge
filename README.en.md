[简体中文](README.md) · [Recording settings](docs/modes.md) · [Test notes](docs/validation.md) · [Report a bug](https://github.com/nanguoopxiao/make-a7c2-great-again/issues)

![Make A7C2 Great Again](assets/cover.svg)

# In-camera video extensions for the Sony α7C II

**Community**　[Join Discord](https://discord.gg/xV2ZpTyDsh) for international discussion or search QQ for group `733421889` to chat in Chinese.

**Camera** Sony α7C II (ILCE-7CM2) · **Firmware baseline** 2.01 · **Desktop app** Windows 10/11 x64

This independent project adds six recording modes to the α7C II. All six have produced short clips on our development camera. Each clip is recorded to the memory card in the camera.

> **Private beta.** No public installer is available yet. The software is free to use. We do not sell activation codes or feature unlocks. The core source code is private. Check [Releases](https://github.com/nanguoopxiao/make-a7c2-great-again/releases) for future downloads.

## Which mode fits your shot?

| System | Mode | File on the card | Why use it? |
| --- | --- | --- | --- |
| NTSC | Full-frame 4K60 | 3840 × 2160 · 59.94p | Keep the wide field of view when you cannot step back. |
| NTSC | Oversampled 1080p60 | 1920 × 1080 · 59.94p | Downsample a 3.5K readout in camera for a Full HD delivery. |
| NTSC | H.265 4K30 | 3840 × 2160 · 29.97p | Record full-frame UHD in 10-bit HEVC. |
| NTSC | 3:2 Open Gate | 3456 × 2304 · 59.94p | Frame once for landscape and portrait edits. |
| PAL | 5.8K oversampled 4K50 | 3840 × 2160 · 50p | Trade some width for finer detail. |
| PAL | 3.2K100p | 3168 × 1782 · 100p | Conform to 25p for four seconds of playback per second captured. |

**v0.1** includes the four NTSC modes. **v0.2** keeps them and adds the two PAL modes. Only the modes for the selected system are available at any given time.

## Two ways to record UHD

The stock camera uses an APS-C / Super 35mm field of view for 4K 50p and 60p. [Sony Help Guide](https://helpguide.sony.net/ilc/2360/v1/en/contents/0404M_angle_of_view.html)

Our full-frame 4K60 mode upscales a roughly 3.5K-wide readout. The 50p mode downsamples a 5760 × 3240 input to UHD. Both produce a 3840 × 2160 file.

![Framing diagram based on two recordings of the same battery label](assets/4k-framing.svg)

In a fixed-camera comparison, the same battery label appeared about **1.16×** as large in the 50p recording. Fine print was slightly easier to read after matching the label size. The illustration shows framing only. The 1.16× figure measures subject size in that shot. This test does not quantify resolving power.

## One take, two edits

![Open Gate framing illustration with 16:9 and 9:16 crops](assets/open-gate.svg)

Starting from a 3456 × 2304 Open Gate file, the largest 16:9 crop is 3456 × 1944. A full-height 9:16 crop gives you 1296 × 2304, enough to deliver 1080 × 1920 without upscaling.

## Recorded clips

The [31-clip data table](docs/data/recordings.csv) includes the two clips used for the framing comparison, seven Open Gate recordings and examples of earlier failures. C0144 decoded for all 624 frames yet showed severe banding. File properties alone cannot establish image quality. The last four rows use saved MP4 metadata from short recordings. We did not decode those four files in full.

## Before testing

The Windows beta includes USB driver setup, Wi-Fi pairing, preflight checks and installation. Driver changes can affect USB card access. The integrated installers have passed offline checks. A complete first installation on an unmodified camera, long recording sessions and restoration to stock remain unverified with these builds.

**Installing modifies system files on the camera.** Earlier builds have frozen during mode changes or started with greyed-out menus. A failed installation could leave the camera unable to start and require paid repair. Avoid using beta software for an irreplaceable shoot.

If a write is interrupted, keep the camera powered and save the error log. Avoid repeated installation or recovery attempts while the result is unknown. For [bug reports](https://github.com/nanguoopxiao/make-a7c2-great-again/issues), include your build, video system, exact sequence of mode changes and whether the battery stayed in the camera. Remove personal details, serial numbers, IP addresses and file paths before sharing.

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
