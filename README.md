# EarMic

**Use your Bluetooth earphone's microphone for voice notes, instead of the phone's mic.**

Records a WhatsApp voice note with your earphones in, and Android picks the phone's mic anyway? EarMic fixes that. It switches the microphone to your earphones only while an app is recording, then lets go, so your music keeps playing in normal stereo the rest of the time.

Free, open source, no ads, no tracking, and no internet permission at all.

[Download the latest APK](../../releases/latest) · [Arabic summary below / ملخص بالعربية](#بالعربية)

<p align="center">
  <img src="docs/screenshot-main.png" width="300" alt="EarMic main screen: modes, devices to leave out, earphone priority">
  <img src="docs/screenshot-settings.png" width="300" alt="EarMic settings: dot position, stop delay, vibration">
</p>

---

## Why

Many earphones have a good microphone (and good noise cancellation for calls), but apps like WhatsApp and Messenger record voice notes from the phone's own mic. Android only moves the mic to your earphones when it thinks a "call" is happening, and that also drops your music to call quality.

EarMic switches the mic by itself, only when you need it.

## Features

- **Three modes**: *Off*, *Auto* and *Always on*.
  - **Auto** (default): when an app starts recording, EarMic moves the mic to your earphones. A moment after the recording ends it lets go, and your music returns to normal.
  - **Always on**: keeps the earphone mic ready the whole time the earphones are connected. (Music sounds like a call in this mode.)
- **Status dot**: yellow while switching, green when you can talk. Six positions to choose from. Hidden in Always on.
- **Vibration when ready**: a small buzz when the earphone mic is ready, with adjustable strength.
- **Quick Settings tile** to switch modes in one tap.
- **A notification with Off / Auto / Always on buttons**, showing the name of your earphones.
- **Works with any Bluetooth sound device** by default, or only with the earphones you choose.
- **Leave out devices** you never want it to touch (a PC, a watch, a car).
- **Earphone priority list**: drag or use the arrows to decide which earphones win when several are connected.
- **Keep waiting in the background for earphones**: stays ready when the earphones are away, so it never misses them coming back.
- **Ignore video recording**: leave your camera app alone.
- **English and Arabic**, with the layout never mirrored, so buttons stay where you expect them.

## Install

1. Open the [Releases](../../releases) page and download `EarMic.apk`.
2. Open it and allow installing from your browser or file manager if Android asks.
3. Open EarMic and give it the permissions it asks for (see below).
4. Pick **Auto**, put your earphones in, and record a voice note.

Updates install over the previous version. The app's *Check for updates* button opens the Releases page.

### Permissions

| Permission | Why |
|---|---|
| Nearby devices (Bluetooth) | to see which earphones are connected |
| Display over other apps | to draw the status dot |
| Notifications | for the always-visible mode notification |
| Run in the background / battery | so Android doesn't stop it |

There is **no internet permission**. EarMic never sends anything anywhere.

## Requirements

- **Android 12 or newer** is the supported target. Developed and tested on a Redmagic 11 Pro (Android 16).
- Android 8 to 11 is included but **untested**: it uses an older Bluetooth call-audio method. Reports are welcome.

## Good to know

- The earphone mic works over Bluetooth's call link, so voice quality is that of a phone call. This is a limit of Bluetooth, not of EarMic.
- Some phones stop background apps aggressively. If EarMic stops noticing your earphones after a long idle time, allow *Auto-start*, *Secondary launch* and *Background running* for EarMic in the phone's battery or app settings. (On Huawei and Honor phones the app shows a card with a shortcut.)
- Other apps may choose a Bluetooth device on their own. A PC or speaker that offers call audio can be picked instead of your earphones. Turning off "phone calls" for that device in the Bluetooth settings, or leaving it out in EarMic, avoids this.

## How it works

On Android 12+, EarMic asks Android to use your earphones as the "communication device" while an app records, and plays a silent track to keep the route steady. In Auto mode it listens for recordings with `AudioRecordingCallback` and ignores a few system audio sources. It stays out of the way during real phone calls. Nothing is recorded or stored by EarMic.

## Building it yourself

The source is in `EarMic.zip`, and the GitHub Actions workflow unpacks and builds it (Kotlin, Gradle, no external libraries). It signs the APK with your own key from two repository secrets: `KEYSTORE_BASE64` and `KEY_PASSWORD`. To make your own build, fork the repository, add your own secrets, and run the workflow. Keep your key private, and keep the same key for every update, otherwise Android won't install the new version over the old one.

## License

Open source under the [MIT License](LICENSE).

---

## بالعربية

**EarMic** تطبيق مجاني ومفتوح المصدر يجعل الأندرويد يستخدم **ميكروفون سماعة البلوتوث** عند تسجيل الرسائل الصوتية (واتساب، ماسنجر وغيرها) بدل ميكروفون الهاتف.

- **ثلاثة أوضاع**: إيقاف، تلقائي، وتفعيل دائم. في الوضع التلقائي يتحول الميكروفون إلى السماعة فقط أثناء التسجيل، ثم تعود الموسيقى بجودتها العادية.
- **نقطة حالة** صفراء أثناء التحويل وخضراء عندما تكون جاهزًا للكلام، مع ست أماكن لاختيارها.
- **اهتزاز عند الجاهزية** بقوة قابلة للتعديل.
- **زر في الإعدادات السريعة** وإشعار فيه أزرار الأوضاع واسم السماعة.
- **استبعاد أجهزة** لا تريد أن يلمسها التطبيق (حاسوب، ساعة، سيارة)، و**ترتيب أولوية** للسماعات.
- **البقاء في الخلفية بانتظار السماعات** حتى لا يفوّت اتصالها من جديد.
- **واجهة بالعربية والإنجليزية** دون قلب مواضع الأزرار.
- **بلا إعلانات، بلا تتبع، وبلا إذن إنترنت**.

**التثبيت**: نزّل `EarMic.apk` من صفحة [الإصدارات](../../releases)، ثبّته، افتح التطبيق وامنحه الأذونات، ثم اختر الوضع التلقائي وسجّل رسالة صوتية والسماعة في أذنك.

**المتطلبات**: أندرويد 12 أو أحدث (جُرّب على Redmagic 11 Pro بأندرويد 16). أندرويد 8 إلى 11 مدعوم لكن لم يُجرَّب بعد.

**ملاحظة**: صوت ميكروفون السماعة عبر بلوتوث بجودة المكالمات الهاتفية، وهذا حدّ من البلوتوث وليس من التطبيق.
