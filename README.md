# SubSok

**Offline live subtitles for Windows.**

Local captions and translated subtitles for Windows x64. Capture a chosen browser tab or Windows application, or convert a local media file to SRT. After the initial model download, inference runs on the computer.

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

