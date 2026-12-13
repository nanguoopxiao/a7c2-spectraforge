![Make A7C2 Great Again · Sony α7C II 机内视频扩展](assets/cover.svg)

# 索尼 α7C II 机内视频扩展

<a id="community"></a>

**加入社群**　中文交流请在 QQ 搜索群号 `733421889`　·　[加入 Discord（国际交流）](https://discord.gg/xV2ZpTyDsh)

[English](README.en.md) · [模式与码率](docs/modes.md) · [内测说明](docs/beta.md) · [开发手记](#notes) · [提交问题](https://github.com/nanguoopxiao/make-a7c2-great-again/issues)

在屋里拍一群人，镜头已经调到最广，机位也退到了墙边。切换到 4K60，站在两侧的人却出了画面。

我们给 Sony α7C II（A7C2）增加了**全幅视角 4K60**，让你在这个机位也能保留广角构图。想用一条素材兼顾横竖屏，可以用 3:2 Open Gate。想把一秒的动作放慢到四秒，可以用 3.2K100p。

> **内测中 · 暂无公开安装包**
>
> 适用机身为 Sony α7C II（ILCE-7CM2），开发基线为原厂固件 **2.01**。内测工具支持 Windows 10 / 11 x64。本项目免费使用，核心源码暂未公开。我们不卖安装包或激活码。公开版本会放在 [Releases](https://github.com/nanguoopxiao/make-a7c2-great-again/releases)。

## 你想拍什么？

| 拍摄需求 | 选择 | 机内录制规格 | 制式 |
| --- | --- | --- | --- |
| 广角拍摄，尽量保留画面两侧 | **全幅视角 4K60** | 3840 × 2160 · 59.94p | NTSC |
| 直接交付全高清，省去后期缩放 | **3.5K 超采 1080p60** | 1920 × 1080 · 59.94p | NTSC |
| 以 10-bit H.265 录制全幅 4K30 | **H.265 4K30** | 3840 × 2160 · 29.97p | NTSC |
| 一次拍摄，兼顾横屏和竖屏 | **3:2 Open Gate** | 3456 × 2304 · 59.94p | NTSC |
| 拍摄产品标签、织物和细线 | **5.8K 超采 4K50** | 3840 × 2160 · 50p | PAL |
| 捕捉高速动作，在 25p 时间线上慢放四倍 | **3.2K100p** | 3168 × 1782 · 100p | PAL |

**v0.1** 提供前四项。**v0.2** 包含这四项，并增加两项 PAL 模式。机身一次使用一种制式，切换制式后可选项目会变化。[查看各档的编码、码率、色度采样和位深 →](docs/modes.md)

## 两种 4K，怎么选？

按[索尼的视角说明](https://helpguide.sony.net/ilc/2360/v1/zh-cn/contents/0404M_angle_of_view.html)，原厂 4K 50p / 60p 使用 APS-C / Super 35mm 等效视角。我们的两个扩展模式在取景和细节之间做了不同的选择。

- **全幅 4K60** 先读出约 3.5K 宽的画面，再上采样到 UHD。机位没法再退时，优先试这一档。
- **5.8K 超采 4K50** 从 5760 × 3240 的有效区域读取图像，机内缩小到 UHD。取景稍窄，适合想多留一点细节的场景。

![同机位构图示意。以全幅 4K60 为基准，5.8K 超采 4K50 画面中同一标签的线性尺寸约为 1.16 倍。](assets/4k-framing.svg)

*按实测比例绘制的构图示意。两边的文件都是 3840 × 2160。1.16 倍是这次拍摄中标签的相对大小，不能用来推算清晰度提高了多少。*

[我们怎样用同一块电池比较两种 4K →](docs/notes/4k.md)

## 同一条素材，横竖各剪一版

用 **Open Gate** 拍一段 3:2 视频。剪横版时，可以上下调整人物的头顶空间。剪竖版时，可以左右移动裁切框，让人物始终留在画面里。

![3:2 的 3456 × 2304 画面可分别裁得 3456 × 1944 的横版和 1296 × 2304 的竖版，图为构图示例。](assets/open-gate.svg)

*橙框为 16:9，绿框为 9:16。图示按实际像素比例绘制。*

## 现在测到哪一步了？

开发机完成过六种模式的短片实录。我们整理了 [31 段开发样片的文件参数（CSV）](docs/data/recordings.csv)，其中也保留了花屏和卡顿的记录。**5.8K 七档均已分批通过实录验证，长时间录制的稳定性仍待实测。** 早期版本出现过切换模式时死机、重启后菜单置灰和短暂卡顿。最近几轮通过了部分复测，仍不能排除偶发问题。

Windows 内测工具已把 USB 驱动准备、Wi-Fi 连接、预检和写入放进同一窗口。当前整包在全新电脑与原厂机身上的首次安装、升级和恢复仍待完整验证。

> **试用风险**　安装会修改机身系统文件。可能出现录制中断、无法开机或恢复失败，严重时需要付费维修。请勿把内测版本用于无法重拍的工作。

[内测前必读](docs/beta.md) · [实机验证记录](docs/validation.md) · [社群与反馈](docs/beta.md#feedback)

<a id="notes"></a>

## 开发手记

| 从现场遇到的问题说起 | 你会读到 |
| --- | --- |
| [同样是 4K，为什么画面大小不同？](docs/notes/4k.md) | 5.8K 在哪里缩成 4K，以及如何把视角和细节分开比较 |
| [624 帧全部解码成功，为什么整段视频还是花的？](docs/notes/100p.md) | 为了录出 3.2K100p，我们怎样追查一幅画面每行相差的 40 字节 |
| [一张校正表，为什么要在开机后再检查？](docs/notes/pixels.md) | 全幅 4K60 怎样沿用每台机身自己的缺陷像素校准数据 |

## 致谢

桌面工具的 USB 适配沿用了 [QAQLeonard / a7c2-tools](https://github.com/QAQLeonard/a7c2-tools) 早期版本的部分实现。USB 通信使用了 [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) 的代码，Windows 驱动准备使用了 [libwdi](https://github.com/pbatard/libwdi)。感谢这些项目的作者和贡献者。

---

由 [@nanguoopxiao](https://github.com/nanguoopxiao) 维护 · 非索尼官方项目 · [项目主页](https://github.com/nanguoopxiao/make-a7c2-great-again)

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
