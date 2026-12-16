<p align="center">
  <img src="docs/subsok-ss.png" width="108" alt="SubSok SS monogram">
</p>

<h1 align="center">SubSok</h1>

<p align="center"><strong>Multilingual live subtitles. Offline on Windows.</strong></p>
<p align="center">Windows x64 · Portable Beta · Local processing after model setup</p>

## 28-second demo

<p align="center">
  <a href="https://github.com/MonChawin/SubSok/raw/refs/heads/main/docs/SubSok-28s-TH-JA-ES-v2.mp4"><img src="docs/subsok-demo-preview-28s.jpg" width="290" alt="Same video displayed in three horizontal panes, with Thai, Japanese and Spanish subtitles"></a>
</p>

[Watch or download the 28-second MP4](https://github.com/MonChawin/SubSok/raw/refs/heads/main/docs/SubSok-28s-TH-JA-ES-v2.mp4). The same English clip plays in all three panels: **Thai** (top), **Japanese** (middle), **Spanish** (bottom). This excerpt asks how many people work at the company (15 permanent employees and 35 freelancers). Each language shows three subtitle cues from unedited SubSok model output. The speakers are cropped from the broadcast, and the last frame holds so viewers can read the final cue. The timing comes from audio replay, not a browser-capture benchmark.

Footage: [VOA Africa / Paul Ndiho](https://www.voaafrica.com/a/technology-report-streaming-live-tv-signals-to-smart-phones/7326316.html), edited excerpt. No endorsement implied.

## App screenshots

**Capture and language settings**

![SubSok Windows audio source and language settings](docs/subsok-windows.png)

<details>
<summary>Subtitle appearance controls</summary>

![SubSok subtitle style settings](docs/subsok-style.png)

</details>

## Video calls

Use SubSok to show translated captions from incoming video-call audio. For a browser call, select the meeting tab in **Browser tab** mode. For a desktop meeting app, select that app under **Windows audio**. Captions appear on your screen only, and SubSok does not use your microphone. Windows app-audio capture has been tested; live calls in specific meeting apps have not yet been verified.

**วิดีโอคอล:** ใช้ SubSok ทำซับแปลจากเสียงคู่สนทนาที่เล่นบนเครื่อง เลือกแท็บประชุม หรือเลือกแอปประชุมในโหมด **เสียงเครื่อง Windows** ซับขึ้นบนจอคุณเท่านั้นและไม่ใช้ไมค์ โหมดจับเสียงแอปผ่านการทดสอบแล้ว แต่ยังไม่ได้ทดสอบกับสายประชุมจริงแต่ละแอป

## Download and start
1. On this repository's **Releases** page, select the intended tagged beta.
2. Under **Assets**, download **SubSok-Windows-x64-Portable.zip**, not the auto-generated **Source code** archive. Verify it against **SHA256SUMS.txt** if downloading via automation.
3. Extract the whole ZIP and open **Start SubSok.cmd**. No separate Python or Ollama setup is needed.
4. In **Models & settings**, select **Lite** and download the selected setup. Plan for roughly 4 GB for initial Lite setup, including the 185 MB portable ZIP, about 3.33 GB of models, and a small runtime. Allow additional space for extraction and download verification.
5. Try the sample clip. For tab capture, use the in-app **Install extension** guidance. The separate Chromium extension must be loaded by the user in this beta; **Windows audio** and **local file → SRT** do not need it.

## Quick start in Thai
เปิด **Releases → Assets** แล้วโหลด **SubSok-Windows-x64-Portable.zip** แตกทั้งโฟลเดอร์และเปิด **Start SubSok.cmd** เลือก Lite ในหน้า **โมเดลและตั้งค่า** แล้วลองเล่นคลิปตัวอย่าง

## Live subtitle timing

Live subtitles may appear about one spoken sentence behind; the delay varies with speech pauses and processing speed.

ซับสดอาจตามเสียงพูดประมาณ 1 ประโยค ขึ้นอยู่กับช่วงหยุดพูดและความเร็วเครื่อง

## What has been checked
- Windows 11 x64 on the developer machine: Lite on CPU, Japanese and English speech to Thai captions, Windows per-process audio, and SRT output.
- This isn't a universal minimum-spec claim. a clean-user install and browser onboarding for the public beta are release gates.
- The portable app is unsigned. Do not turn off Windows security if a download is flagged.

See [the demo plan](DEMO-PLAN.md), **INSTALL.md**, **PRIVACY.md**, **CHANGELOG.md** and **CREDITS.txt**. Public release requires an approved software license and review of bundled third-party distribution obligations.

