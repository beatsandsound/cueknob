# CueKnob (beta)

[Deutsch](README.de.md)

<p align="center"><img src="images/cueknob-en.png" width="640" alt="CueKnob in both looks: Mini console and Standard"></p>

**Control your Universal Audio Apollo headphone volume from your Mac.** A small menu bar app
for the headphones and monitor: level, mute, mono, presets and optional limits.

> **Unofficial.** Not made, supported or reviewed by Universal Audio. “Apollo”, “UAD” and
> “Universal Audio” are trademarks of their owners. The app uses undocumented interfaces and
> may stop working with any update. Use at your own risk.

> **Before you start: take your headphones off and turn your monitors down.**

## You need
- Mac with Apple silicon (M1 or later), macOS 13 or later
- Universal Audio’s UAD software and an Apollo interface

So far it is only tested on an **Apollo Twin X** (UAD software 11.9.0, macOS 27.2). Other
models are what this beta is for.

## Download and install
1. Get `CueKnob-….zip` from [Releases](https://github.com/beatsandsound/cueknob/releases), unzip it and
   drag `CueKnob.app` into **Applications**.
2. Open it. macOS says it cannot verify the app, because it is not notarized by Apple. Click
   **Done** (do not move it to the Trash).
3. **System Settings → Privacy & Security**, scroll down, click **Open Anyway** next to
   CueKnob and confirm.
4. A knob icon appears in the menu bar.

## First start
- The app asks about a headphone limit (−20 dB suggested) and whether it may look for new
  versions.
- It stays locked until you check it: turn the headphone volume on the device. Does the value
  in the app follow, all the way down to “off”? Then click **Matches**. Same for the monitor.
- If the value does **not** follow, or the app cannot read the knob: do not confirm. Click
  **Copy diagnostics** and send it.
- After confirming, keep the headphones off for the first changes from the app: do they arrive
  at the same headphone output?

## Sleep
After waking, CueKnob needs a few seconds until everything can be used again.

If your Apollo shows as offline afterwards: switch it off, wait 10 seconds, switch it on
again, and please tell me. Don’t rely on this beta during a recording.

## What to try
- Slider or fader, plus/minus, mute, presets
- Headphone mute: the control stays where it is (faded) and the same level comes back
- Mono for headphones and monitor, also clicked in UAD Console
- Separate headphone mixes, if you use them: does mono switch the right one?
- Sleep: is the Apollo still online afterwards, and does the headphone level stay where it
  was?
- Settings → General → Look → “Mini console”; German is available there too

## Feedback
[Open an issue](https://github.com/beatsandsound/cueknob/issues/new/choose) or send me a message.
Please include the **Copy diagnostics** text (also if everything works), Thunderbolt or USB,
and what worked and what did not. Issues are public.

## Privacy
The app sends nothing about you. If you allow the update check, it loads one small file from
GitHub at most once a day; GitHub sees your IP address. Copy diagnostics only fills your
clipboard: device, versions and Mac model, no serial numbers.

## Remove
Switch off “Launch at login”, quit the app and move it to the Trash.

## Made with AI
CueKnob is developed with help from AI coding assistants (including Claude Code).

## License
MIT License with Commons Clause: free to use and share, **not to sell**. See [LICENSE](LICENSE).
The source code is not published during the beta.
