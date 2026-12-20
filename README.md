<div align="center">

<img src="docs/logo.png" width="96" alt="boo logo">

# boo

**Talk, share, hang out.** Crystal‑clear voice, camera and screen sharing with almost no delay, on Windows and Android.

[![Latest release](https://img.shields.io/github/v/release/dramaqueen-1/boo?style=for-the-badge&color=8E7DFF&label=release)](https://github.com/dramaqueen-1/boo/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-5CC8FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dramaqueen-1/boo/releases/latest/download/boo.exe)
[![Android](https://img.shields.io/badge/Android-8%2B-34D399?style=for-the-badge&logo=android&logoColor=white)](https://github.com/dramaqueen-1/boo/releases/latest/download/boo-android.apk)

<img src="docs/hero.jpg" alt="boo on Android: voice channels, a call with a live screen share, the check before joining, and private messages" width="100%">

</div>

## Download

| | |
|---|---|
| 🪟 **Windows 10 / 11** | [**boo.exe**](https://github.com/dramaqueen-1/boo/releases/latest/download/boo.exe) · one file, nothing to install |
| 🤖 **Android 8+** | [**boo-android.apk**](https://github.com/dramaqueen-1/boo/releases/latest/download/boo-android.apk) · install once, it updates itself |
| 🖥️ **Your own server** | [Linux](https://github.com/dramaqueen-1/boo/releases/latest/download/boo-server-linux-x86_64) · [Windows](https://github.com/dramaqueen-1/boo/releases/latest/download/boo-server-setup.exe) · or **Settings → Server → Host a server** in the app |

Every file is signed. The apps check the signature of every update before installing it, and keep themselves up to date.

## Why boo

- 🎙️ **Voice that just works.** Echo cancelling, noise suppression and automatic gain, a jitter buffer that adapts to your connection, and loss recovery that hides dropped packets. Mic sensitivity: automatic, or set it yourself.
- 🖥️ **Screen sharing up to 4K / 60 fps** with the sound of your PC or phone, in AV1, HEVC or H.264 on your graphics card. It stays sharp on text and smooth in games, and uses a fraction of the bandwidth.
- 📷 **Camera** on PC and phone, up to the camera's best quality. Others' videos can be paused to save data.
- ✅ **Check before joining.** Pick and test your microphone and speakers, see your camera, join muted or deafened.
- 💬 **Chat, private messages and files.** Photos, videos and files in any chat; messages reach people who are offline; notifications on the phone.
- 📱 **One person on PC and phone.** Scan a code to use your account on your phone. Your profile follows you, and voice moves to the device you join on.
- 🔁 **You stay you.** Reinstalling or deleting the app's data brings you back as the same person, never a new account.
- 🛡️ **Your server, your rules.** Join by request, admins tied to their devices, bans, channel access, file limits, and a live dashboard.

## Screenshots

<table>
<tr>
<td align="center"><img src="docs/android-voice.png" width="250"><br><sub>Voice channels and the call bar</sub></td>
<td align="center"><img src="docs/android-call.png" width="250"><br><sub>In a call with a live screen share</sub></td>
<td align="center"><img src="docs/android-prejoin.png" width="250"><br><sub>Check before joining</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/android-chat.png" width="250"><br><sub>Private messages</sub></td>
<td align="center"><img src="docs/android-people.png" width="250"><br><sub>People, online and offline</sub></td>
<td align="center"><img src="docs/android-settings.png" width="250"><br><sub>Your profile and settings</sub></td>
</tr>
</table>

<div align="center">
<img src="docs/windows.jpg" alt="boo on Windows: a voice channel with a screen share" width="100%">
<br><sub>boo on Windows</sub>
</div>

## Getting started

1. **Download** boo for your device (above) and open it.
2. **Pick a server:** the official one (an admin lets you in), or an invite link someone sent you.
3. **Join a voice channel.** That's it.

Already using boo on your PC? On the phone, tap **Link to my PC** and scan the code from **Settings → Profile → Your phone** on the PC.

### Host your own server

In the Windows app: **Settings → Server → Host a server**. Run it on this PC, or install it on a Linux machine over SSH; you get a link to share and an admin code. On a Linux server, type `boo` in the terminal for a menu (link, admin code, port, people, logs, updates).

## Privacy and security

- Everything travels encrypted (QUIC with TLS 1.3, pinned to your server's certificate).
- You are identified by a secret key that only your devices hold, never by a password or a phone number.
- Admin rights belong to the admin's own devices: a copied key comes in as a member only.
- After a reinstall, Windows restores your identity from its encrypted credential store. On Android the server keeps a copy that is sealed with a key only your phone can make, so nobody else, the server included, can open it.
- Updates are verified with an Ed25519 signature before they are installed.

## Releases

Each release lists what changed: see [Releases](https://github.com/dramaqueen-1/boo/releases). This repository hosts the release files and the official server list (`servers.json`) that the apps read.

---

<div dir="rtl" align="right">

### فارسی

**boo** برنامه‌ای برای گفت‌وگوی صوتی، دوربین و اشتراک صفحه با کیفیت بالا و تأخیر بسیار کم است، برای ویندوز و اندروید.

- **دانلود:** [ویندوز](https://github.com/dramaqueen-1/boo/releases/latest/download/boo.exe) · [اندروید](https://github.com/dramaqueen-1/boo/releases/latest/download/boo-android.apk)
- صدای شفاف با حذف اکو و نویز، و تنظیم حساسیت میکروفون (خودکار یا دستی)
- اشتراک صفحه تا 4K و ۶۰ فریم همراه با صدا، و دوربین با بالاترین کیفیت
- بررسی میکروفون، بلندگو و دوربین پیش از ورود به کانال
- پیام خصوصی، ارسال عکس و فایل، و اعلان روی گوشی
- یک حساب روی کامپیوتر و گوشی: با اسکن یک کد، همان شخص هستید
- با حذف و نصب دوبارهٔ برنامه، حساب شما همان قبلی می‌ماند
- برنامه‌ها خودشان به‌روز می‌شوند و همهٔ فایل‌ها امضا شده‌اند

</div>
