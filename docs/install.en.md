[Project home](../README.en.md) · [简体中文](install.md) · [Recording settings](modes.md) · [Troubleshooting](#trouble)

# Installing SpectraForge v0.1 on the Sony α7C II

> [!IMPORTANT]
> **If you have ever installed other third-party firmware, fully restore Sony's original firmware 2.01 before installing SpectraForge.**
>
> **Stop if you cannot confirm that the camera is back on stock firmware. Otherwise, we cannot reliably diagnose any problems that arise.** Resetting camera settings alone does not reinstall Sony firmware.

**ILCE-7CM2 · Stock firmware 2.01 · Windows 10 or 11, 64-bit**

Start with the USB cable **unplugged**. The installer identifies the camera over USB, then writes the extension over Wi-Fi. You don’t need to copy anything to a memory card.

> [!WARNING]
> This unofficial extension changes camera system files. The camera may freeze, stop recording or fail to start. Use only a camera you own or have permission to modify. This guide covers a first installation. If you’ve used another modification, installed SpectraForge before or recently restored Sony firmware, [check the reinstall notes](#reinstall) first.

## Before you connect

Download the [v0.1 beta from GitHub Releases](https://github.com/nanguoopxiao/a7c2-spectraforge/releases/tag/v0.1). Under **Assets**, select the file ending in `B01-QQ.zip`. The pinned announcement in [QQ group 733421889](../README.md#community) has the extraction password. Use an AES-compatible tool such as 7-Zip to extract the entire folder. Close other camera software and connect only one camera.

Use a charged battery, a USB-C data cable and a Wi-Fi network that both devices can join. Switch the camera to Movie mode. Check the settings below, stop recording, exit playback and wait for the access lamp to go out.

| Camera MENU | Setting |
| --- | --- |
| Setup → Setup Option → [Version](https://helpguide.sony.net/ilc/2360/v1/en/contents/202h_version.html) | Check the **body** version is **2.01**. |
| Setup → Area/Date → [NTSC/PAL Selector](https://helpguide.sony.net/ilc/2360/v1/en/contents/0601_pal_ntsc_select.html) | Skip this if already on **NTSC**. If you switch, let the camera restart before connecting. |
| Shooting → Image Quality/Rec → [File Format](https://helpguide.sony.net/ilc/2360/v1/en/contents/0412B_file_format.html) | **XAVC S HD** |
| Shooting → Image Quality/Rec → [Movie Settings](https://helpguide.sony.net/ilc/2360/v1/en/contents/0412B_movie_setting.html) → Rec Frame Rate | **60p**. Together with XAVC S HD, this is the stock HD60 setting the installer asks for. |

The installer is in Chinese. The button labels below match the app. Screenshots show an offline demonstration of v0.1.

## 1 · USB connection

Open `SpectraForge-Installer.exe` in the extracted folder. Read the warning, acknowledge it if you accept the risk and select **进入工具箱** (Open toolbox). Click **开始连接** (Start connection).

![Start connection is the orange button on the right](../assets/install/start.png)

- If the driver page opens, first-time users can select **准备驱动并测试** (Set up and test drivers). Read the WinUSB prompt before authorizing any changes. This requests administrator access and may install a driver and add a driver certificate to the Windows trusted root and publisher stores. The camera may lose its drive letter and USB access in other apps may change.
- If you see **现在可以插线了** (Connect the cable now), skip driver setup.

Wait for **监听已就绪** (Ready) or **现在可以插线了**. Connect the cable and select **MassStorage (MSC)** on the camera if prompted. [Sony’s USB instructions](https://helpguide.sony.net/ilc/2360/v1/en/contents/0903_connection_pc.html)

**Keep the cable plugged in after the driver check.** Click **继续 USB 连接** (Continue USB connection) if it appears. Wait for step 2 before disconnecting.

<details>
<summary>Show the driver setup screen</summary>

![Use the orange button on the left for first-time driver setup](../assets/install/drivers.png)

</details>

## 2 · Wi-Fi verification

When the installer shows **通过 Wi-Fi 连接** (Connect via Wi-Fi), make sure card activity has stopped, unplug USB and **leave the camera on**.

1. On the camera, go to MENU → Network → Wi-Fi → [Wi-Fi Connect](https://helpguide.sony.net/ilc/2360/v1/en/contents/221h_wifi_connection.html) → On. Use [Access Point Set.](https://helpguide.sony.net/ilc/2360/v1/en/contents/0706_access_point_manual.html) to join the same network as the PC if needed.
2. Open [Display Wi-Fi Info.](https://helpguide.sony.net/ilc/2360/v1/en/contents/0706_display_wireless_lan_info.html) in that menu. Note the camera’s current IP address, then return to HD60 live view.
3. Enter that address in the installer. The grey text is an example. Click **连接并核对** (Connect and verify) and wait for **连接成功** (Connected).

![Enter the camera’s current IP address above the orange button](../assets/install/wifi.png)

## 3 · Preflight and backup

Click **安装预检与备份** (Check and back up). The app checks the camera and saves an installation record on the PC. You don’t need to supply a firmware backup.

Look for **可以安装 v0.1** (Ready to install v0.1) and four NTSC modes. Click **查看并确认安装** (Review installation). You can still cancel. Stop if the version or proposed action is unexpected.

<details>
<summary>Show the preflight result</summary>

![The four NTSC modes are ready for confirmation](../assets/install/ready.png)

</details>

## 4 · Write, verify and restart

Review the version and record location in the confirmation dialog. Confirming starts the write. The **2.00** value prepares the camera’s updater for a possible future return to Sony firmware. The underlying firmware remains **2.01**.

> [!IMPORTANT]
> Keep power and Wi-Fi stable. Prevent the PC from sleeping. Don’t record, change modes or power off during the write. If the connection drops or the result is unclear, keep the camera powered and save the log.

1. Wait for **v0.1 写入成功** (Write successful). Click **结束临时连接** (End temporary connection).
2. Wait for the green banner **v0.1 写入成功 · 电脑连接已关闭**. The app returns to step 1. You’re done with the PC.
3. Switch the camera off. Wait until it has shut down and the access lamp is off. Disconnect USB and external power, remove the battery for about **10 seconds**, then reinsert it and switch on. A quick OFF/ON may preserve the previous session.

<details>
<summary>Compare the two success screens</summary>

![Files verified. Click the orange button to end the temporary connection](../assets/install/written.png)

![Green banner confirming the PC connection has closed](../assets/install/restart.png)

</details>

## Find the new modes

In NTSC Movie mode, open **MENU → Shooting → Image Quality/Rec → Extended Video Formats** (扩展视频格式). v0.1 offers full-frame 4K60, oversampled 1080p60, H.265 4K30 and 3.5K60 Open Gate.

Give live view a few seconds to settle after startup or a mode change. Record a short test clip, stop and play it back in the camera. To leave an extension mode, select a stock **File Format**. You won’t need to reinstall after changing the battery.

<a id="trouble"></a>

## Troubleshooting

| What happened | What to do |
| --- | --- |
| Camera not detected | Check **操作日志** (Log). If the app is still waiting for a cable, cancel the wait and check the cable and MSC setting. Leave it connected during an active driver operation. |
| Missing IP or failed connection | Check the camera’s current IP and the network on both devices. Guest networks may isolate devices. |
| Preflight asks for NTSC | Before writing, end the temporary connection, switch to NTSC and let the camera restart. If it already restarted, select **返回 USB 重新连接**. Repeat step 1 even if the IP stayed the same. |
| Disconnected during writing or result unknown | Keep power connected. Save the log. Don’t reinstall, clean up files or remove the battery. |
| The extension menu stays grey after installation | Stop switching modes. After disconnecting the installer and waiting for card activity to finish, follow the [full power cycle instructions](#dynamic-loading) below. |

<a id="reinstall"></a>

### Previously modified or restored cameras

The v0.1 installer cannot overwrite an existing installation or downgrade v0.2. If you see **目标已有文件，停止覆盖** (Target already exists) after a Sony firmware restore, leave the files in place.

Click **打开记录文件夹** (Open records folder) at the bottom and keep the original successful installation record under `installations`. A failed preflight may create another `receipt.json`. Selecting a file in the cleanup dialog starts the cleanup process immediately. If unsure, stop and ask for help.

Use **操作日志 → 复制本次错误** to copy the error. Remove serial numbers, IP addresses and personal paths before [reporting a problem](https://github.com/nanguoopxiao/a7c2-spectraforge/issues). Please keep full receipts and backups private.

<a id="dynamic-loading"></a>

## Wait a few seconds after startup or a mode change

SpectraForge loads its components dynamically. **After turning on the camera or switching extension modes, wait a few seconds for live view to settle and the menu to become available before changing settings or recording.** Some options may briefly appear grey during loading.

If the entire extension menu stays grey in shooting standby, the extension may have failed to start and disabled its controls as a precaution. A full power cycle usually restores the menu without reinstalling.

> [!WARNING]
> **Only follow these steps after a successful installation and disconnection from the PC. If a write is in progress, the connection dropped during a write or the result is uncertain, keep power connected and leave the battery in place.**

1. Stop recording and exit playback. Wait for the access lamp to go out, switch off the camera and let it shut down completely.
2. Disconnect USB and all external power. [Remove the battery](https://helpguide.sony.net/ilc/2360/v1/en/contents/0001D_insert_battery.html) for about **10 seconds**, reinsert it and switch on.
3. Wait a few seconds and check **Extended Video Formats**. If the menu is still grey, [report the problem](beta.md#feedback) with the video system and recording setting you used.

[Project home](../README.en.md) · [Recording settings](modes.md) · [Test notes](validation.md)
