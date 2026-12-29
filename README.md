# SecurityWatch

An anti-theft app for your own Android phone. When somebody enters a wrong PIN, it takes a photo, notes where the phone is
and can send you an email with both. Free, without ads and without an account.

**[Download](../../releases)** · [Report a problem](../../issues/new/choose) ·
[Support on Ko-fi](https://ko-fi.com/rmiroslavov)

This repository holds the downloads, the license and the place to report problems. The source code is not public.

## What it does

- **Wrong PIN:** a photo and/or video with the front camera, back camera or both, and the location.
- **Unlocks (optional):** an alert when your PIN, pattern or password was used, or for every unlock. From Android 11 it can
  tell the PIN from your fingerprint or face.
- **Guard mode:** records every unlock while the phone is out of your hands, for a set time or until you turn it off. There
  is also a tile for the quick settings.
- **Restart and SIM card:** an alert when the phone has been switched on or another SIM card is in it.
- **App lock (optional):** SecurityWatch opens with your fingerprint or its own password, not with the phone's PIN. If somebody
  changes that PIN or adds a fingerprint, only the app password counts, and you get an alert.
- **Last alert:** when protection is turned off, you get a photo and the location first.
- **Email alerts:** sent directly from the phone with your own mail account, also while it is locked. Large files can go to
  your own Google Drive instead. Without a connection they wait and go out later.
- **Commands by SMS (optional):** `locate`, `status`, `photo`, `video`, `ring`, `lock` and `guard on/off` for a lost phone,
  each with a secret word and, if you like, only from numbers you trust.
- **History on the phone:** everything can be seen in the app, and is deleted by itself after 30 days unless you choose
  otherwise.

## It never works in secret

SecurityWatch is made for your own phone, not for watching somebody else.

- While it is armed, a notification says so. Without the permission for notifications it records nothing.
- Arming it takes Android's own page for device admin apps, which says what the app may do.
- It has a normal icon and can be disarmed at any time, in the app (with the app password, if you have set one) or in Android's
  settings. It then takes one last photo, sends one last alert and says so.

Installing it on the phone of somebody who doesn't know about it is against the [license](LICENSE.md) and illegal in many
countries.

## What you need

Android 8 or newer, with a screen lock. It has been tested mostly on a Samsung Galaxy S24 Ultra. If something is wrong on
your phone, please [tell us](../../issues/new/choose).

## Installing

1. Open the newest version under [Releases](../../releases) on your phone, download `SecurityWatch-….apk` and open it.
   Android asks whether your browser may install apps; allow it.
2. Open SecurityWatch. Its **setup guide** takes you through everything: what to allow, how to arm it, how to get alerts by
   email, and how to test it. You find it again under **About**.

For the emails you need a Gmail account with 2-Step Verification and an *app password*, or another provider that allows
sending by SMTP with a password. Personal Outlook and Hotmail accounts no longer do, but alerts can be sent *to* them.

**If Android says "Restricted setting"** (Android 13 and newer, for apps from outside a store): open Android's Settings ›
Apps › SecurityWatch, tap the three dots at the top and choose **Allow restricted settings**. Then try again.

Depending on your country and Android version, Android may show a warning or ask for more steps for apps from outside its
store.

### Is my file the real one?

Only download SecurityWatch from this page. Every release has a file ending in `.sha256` with the checksum of the APK. The app
is signed with a certificate that has this SHA-256 fingerprint:

```
4C:64:0B:C3:42:DA:E1:D6:73:A9:E1:2D:2F:F2:7E:21:EF:4D:A0:25:E9:61:20:56:5E:91:81:EA:6B:78:15:F7
```

Android only installs an update signed with the same certificate.

## Versions

| Channel | What it is |
| --- | --- |
| **Stable** | Finished versions, for everybody. This is what the app offers unless you choose otherwise |
| **Release candidate** | The next version a little earlier, marked *Pre-release*. It may still have bugs, and reports are welcome |

You choose the channel in the app under **About**. It looks for a new version once a day, unless you turn that off, and
installs it only when you tap **Update now**. With release candidates you also get the stable version as soon as it is out.
Android can't go back to an older version without uninstalling the app, which deletes its history.

## Good to know

- After a restart, Android starts apps only once the phone has been unlocked for the first time. Until then no app of this
  kind can work.
- After a restart or an update, Android 14 and newer give the app no camera until it has been opened once. A notification
  reminds you.
- Some phones stop apps in the background. Allow unrestricted battery use, the app offers it under Health.
- With the same mobile operator, another SIM card may go unnoticed: Android doesn't let apps read its number.
- Whoever knows the phone's PIN can deactivate and uninstall any app in Android's settings, this one too. You get an alert if the
  phone is online at that moment. Add a second address for alerts that isn't signed in on the phone: a thief can delete what
  arrives there.
- It can't prevent theft or find a phone that is switched off or offline. Keep Google's *Find Hub* or your maker's service on
  as well.

## Privacy

Photos, videos, locations and settings stay on your phone. There are no ads, no analytics and no account, and nothing is sent
to the developer. Passwords are stored encrypted. The app goes online only for:

- **emails**, through the mail provider you set up;
- **Google Drive**, if you connect it. The app can only see files it has put there itself;
- **updates**, by reading a small file on this page once a day;
- **the location**, which Google Play services may look up over the network.

Photos of people and recordings with sound can be subject to the law where you live. You are responsible for what you do with
them.

## Support

SecurityWatch is free and stays complete without paying. If it helps you, you can support its development on
[Ko-fi](https://ko-fi.com/rmiroslavov). Thank you!

The app asks for it at most every three months, on its overview and never with a notification. "Don't ask again" ends that.

## License

Free to use, not open source: see [LICENSE.md](LICENSE.md). SecurityWatch is built with open source projects, listed with
their licenses in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Android, Google Drive, Gmail, Outlook, Samsung and other names belong to their owners. SecurityWatch is not connected with or
approved by them.
