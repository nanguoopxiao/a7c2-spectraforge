![SpectraForge · Sony α7C II 机内视频扩展](assets/cover.svg)

# SpectraForge · 索尼 α7C II 机内视频扩展

<a id="community"></a>

**[下载 v0.1 内测包](https://github.com/nanguoopxiao/a7c2-spectraforge/releases/tag/v0.1)**　与 QQ 群此前提供的安装包相同。请选择 `B01-QQ.zip` 结尾的附件，解压口令见 QQ 群 `733421889` 群公告。

**[v0.11 更新预告](https://github.com/nanguoopxiao/a7c2-spectraforge/releases/tag/v0.11-preview)**　修复 OG 防抖、放大对焦、对焦框显示及开机菜单偶发置灰问题。暂未提供 v0.11 安装包。

**[第一次刷入？查看 v0.1 图文教程](docs/install.md)**　先别插线，等工具提示再连接相机。

[全部版本与更新说明](https://github.com/nanguoopxiao/a7c2-spectraforge/releases) · [加入 Discord](https://discord.gg/xV2ZpTyDsh)

[English](README.en.md) · [模式与码率](docs/modes.md) · [内测说明](docs/beta.md) · [开发手记](#notes) · [提交问题](https://github.com/nanguoopxiao/a7c2-spectraforge/issues)

**适用机型**　Sony α7C II（ILCE-7CM2） · 原厂固件 **2.01** · Windows 10 / 11 x64

项目免费使用，核心源码暂未公开。

**v0.1** 首发全幅 4K60、超采 1080p60、H.265 4K30 和 3:2 Open Gate。<br>
**v0.2** 将保留以上四项，新增 5.8K 超采 4K50 和 3.2K100p。

## v0.1 · 4 种 NTSC 模式，共 23 档

下表按编码、色度采样和位深分列。数字为标称码率（Mbps），每个数字代表一档，横线表示该组合不可选。

| 模式与机内文件 | H.264<br>4:2:0 8-bit | H.264<br>4:2:2 10-bit | H.265<br>4:2:0 10-bit | H.265<br>4:2:2 10-bit |
| :--- | :---: | :---: | :---: | :---: |
| **全幅视角 4K60**<br>3840 × 2160 · 59.94p | 150 | 200 | 150、75、45 | 200、100 |
| **3.5K 超采 1080p60**<br>1920 × 1080 · 59.94p | 50、25 | 50 | — | — |
| **全幅 H.265 4K30**<br>3840 × 2160 · 29.97p | — | — | 100、50、30 | 140、70、42 |
| **3:2 Open Gate**<br>3456 × 2304 · 59.94p | 150 | 200 | 150、75、45 | 200、100 |

例如，超采 1080p60 有两档 **50 Mbps**。选 H.264 4:2:0 是 8-bit，选 H.264 4:2:2 是 10-bit。

## v0.2 · 新增 2 种 PAL 模式、14 个录制档位

v0.2 将提供 **6 种模式、37 个录制档位**。切换到 PAL 后可选下表两项，切回 NTSC 可用上面的四项。码率单位为 Mbps。

| 模式与机内文件 | H.264<br>4:2:0 8-bit | H.264<br>4:2:2 10-bit | H.265<br>4:2:0 10-bit | H.265<br>4:2:2 10-bit |
| :--- | :---: | :---: | :---: | :---: |
| **5.8K 超采 4K50**<br>3840 × 2160 · 50p | 150 | 200 | 150、75、45 | 200、100 |
| **3.2K100p**<br>3168 × 1782 · 100p | 100 | — | 200、100、60 | 280、140、84 |

**5.8K 超采 4K50** 的七档均已分批通过实录验证，长时间录制的稳定性仍待实测。**3.2K100p** 在 25p 时间线上可做四倍慢动作。

> **试用提示**　本项目为非官方扩展，使用时可能出现死机等问题，请阅读[内测说明](docs/beta.md)并自行承担使用风险。

[拍摄与选档指南](docs/modes.md) · [实机验证记录](docs/validation.md) · [社群与反馈](docs/beta.md#feedback)

## 两种 4K，怎么选？

按[索尼的视角说明](https://helpguide.sony.net/ilc/2360/v1/zh-cn/contents/0404M_angle_of_view.html)，原厂 4K 50p / 60p 使用 APS-C / Super 35mm 等效视角。我们的两个扩展模式在取景和细节之间做了不同的选择。

- **全幅 4K60** 先读出约 3.5K 宽的画面，再上采样到 UHD。机位没法再退时，优先试这一档。
- **5.8K 超采 4K50** 从 5760 × 3240 的有效区域读取图像，机内缩小到 UHD。取景稍窄，适合想多留一点细节的场景。

![两幅 3840 × 2160 画面。右图 4K50 中的电池标签比左图 4K60 宽约 16%，左右两侧的圆点也移出了画面。](assets/4k-framing.svg)

两段成片都是 3840 × 2160。看图中的标尺，在这次同机位、同焦距的对照中，右图的电池标签宽度约为左图的 **1.16 倍**。这个倍数只反映构图差异，不能用来推算清晰度。

[我们怎样用同一块电池比较两种 4K →](docs/notes/4k.md)

## 同一条素材，横竖各剪一版

用 **Open Gate** 录下 3456 × 2304 的 3:2 画面。剪横版时保留原片的全宽，上下移动裁切框就能调整人物的头顶空间。剪竖版时保留原片的全高，左右移动裁切框就能跟随人物。

![左图为 3:2 原片，中图是橙框内的 16:9 横版，右图是绿框内的 9:16 竖版。三幅图中帆船和太阳大小相同。](assets/open-gate.svg)

三幅图按同一比例显示，帆船和太阳大小不变。以图中的居中裁切为例，橙框上下各裁 180 像素，保留 **3456&nbsp;×&nbsp;1944**。绿框左右各裁 1080 像素，保留 **1296&nbsp;×&nbsp;2304**。

<a id="notes"></a>

## 开发手记

| 从现场遇到的问题说起 | 你会读到 |
| --- | --- |
| [同样是 4K，为什么画面大小不同？](docs/notes/4k.md) | 5.8K 在哪里缩成 4K，以及如何把视角和细节分开比较 |
| [3.2K100p 是怎样录成的？](docs/notes/100p.md) | 从图像行距到逐帧检查，了解高速录制的开发过程 |
| [一张校正表，为什么要在开机后再检查？](docs/notes/pixels.md) | 全幅 4K60 怎样沿用每台机身自己的缺陷像素校准数据 |

## 致谢

桌面工具的 USB 适配沿用了 [QAQLeonard / a7c2-tools](https://github.com/QAQLeonard/a7c2-tools) 早期版本的部分实现。USB 通信使用了 [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) 的代码，Windows 驱动准备使用了 [libwdi](https://github.com/pbatard/libwdi)。感谢这些项目的作者和贡献者。

---

由 [@nanguoopxiao](https://github.com/nanguoopxiao) 维护 · 非索尼官方项目 · [项目主页](https://github.com/nanguoopxiao/a7c2-spectraforge)

<a name="english-overview"></a>

**English** · [Recording modes, availability, test results and risks](README.en.md)

## 支持项目

每增加一个拍摄模式，我们都要反复分析固件、调试代码，再拿起相机一遍遍试拍。你的支持能帮我们分担 AI 辅助开发的 Token 费用、实机测试和机身维修开销。

**项目免费使用，赞助完全自愿，不影响任何功能。** 点击二维码可查看大图。

<table>
  <tr>
    <td align="center"><a href="assets/support/wechat.png"><img src="assets/support/wechat.png" alt="微信支付赞助码" width="200"></a><br><strong>微信支付</strong></td>
    <td align="center"><a href="assets/support/alipay.png"><img src="assets/support/alipay.png" alt="支付宝赞助码" width="200"></a><br><strong>支付宝</strong></td>
    <td align="center"><a href="assets/support/usdt-bsc.png"><img src="assets/support/usdt-bsc.png" alt="USDT 收款码，仅限 BNB Smart Chain" width="200"></a><br><strong>USDT · BEP20</strong></td>
  </tr>
</table>

**USDT 收款地址**　仅限 **BNB Smart Chain（BSC / BEP20）** 网络。转账前请核对币种、网络和完整地址。

```
0xbb874c3fa15554467ffeb593ce54b5d719550622
```
