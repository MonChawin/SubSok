<p align="center">
  <img src="docs/subsok-ss.png" width="108" alt="SubSok SS monogram">
</p>

<h1 align="center">SubSok</h1>

<p align="center"><strong>Multilingual live subtitles. Offline on Windows.</strong></p>
<p align="center">Windows x64 · Public Beta · Local processing after setup</p>

## Live subtitle demos

Three separate 26-second clips, each with its own original audio and a different subtitle language.

| French audio → Thai subtitles | Syrian Arabic audio → English subtitles | Yunnan Mandarin audio → Japanese subtitles |
| :---: | :---: | :---: |
| [![French to Thai demo](docs/demo/french-to-thai.jpg)](https://github.com/MonChawin/SubSok/raw/refs/heads/main/docs/demo/french-to-thai.mp4) | [![Syrian Arabic to English demo](docs/demo/arabic-to-english.jpg)](https://github.com/MonChawin/SubSok/raw/refs/heads/main/docs/demo/arabic-to-english.mp4) | [![Yunnan Mandarin to Japanese demo](docs/demo/mandarin-to-japanese.jpg)](https://github.com/MonChawin/SubSok/raw/refs/heads/main/docs/demo/mandarin-to-japanese.mp4) |
| [Download MP4](https://github.com/MonChawin/SubSok/raw/refs/heads/main/docs/demo/french-to-thai.mp4) | [Download MP4](https://github.com/MonChawin/SubSok/raw/refs/heads/main/docs/demo/arabic-to-english.mp4) | [Download MP4](https://github.com/MonChawin/SubSok/raw/refs/heads/main/docs/demo/mandarin-to-japanese.mp4) |

These are uncorrected Lite-model subtitles. The clips played at normal speed through Windows app-audio capture. The videos display each subtitle when SubSok emitted it; there are no added freeze frames. The source language was selected manually for each clip. Some words are mistranscribed or untranslated, particularly in the dialect samples. Subtitle latency varies. [Footage credits and licenses](docs/demo/credits.md).

**ไทย:** คลิปแยก 3 ตัวอย่าง ได้แก่ ฝรั่งเศส → ไทย, อาหรับซีเรีย → อังกฤษ และจีนยูนนาน → ญี่ปุ่น ใช้เสียงต้นฉบับและซับที่โปรแกรมสร้างจริง ไม่แก้คำที่ถอดผิดหรือหยุดภาพ

## App screenshots

These screenshots show the current Windows development build. Linking your own model files and setting a word limit in the dedicated Export SRT screen are not included in the downloadable beta ZIP yet.

**Capture and language settings**

![SubSok Windows audio source and language settings](docs/subsok-windows.png)

**Models & settings**

![SubSok model settings with installed models, local-model linking, and model choices](docs/subsok-model-settings.png)

**SRT export**

![SubSok SRT export with language choices and maximum words per subtitle](docs/subsok-srt.png)

<details>
<summary>Subtitle appearance controls</summary>

![SubSok subtitle style settings](docs/subsok-style.png)

</details>

## Signal Lab

![SubSok Signal Lab in the main window, showing a WAV waveform, local Thai translation, and synthetic bird Morse controls](docs/subsok-signal-lab.png)

Open **Signal Lab** from the SubSok sidebar. It opens in the same window and keeps the current clip and decoded text when you switch pages. Load a WAV to see its waveform and decode ggwave, or type text to create a ggwave WAV. To translate decoded text offline, select a target language and use the installed Gemma model. Speech audio still uses the main subtitle or file-to-SRT modes.

**Bird mode** makes synthetic chirps from Morse code and decodes matching WAV files. It does not identify or translate real birds. No microphone or cloud service is used by Signal Lab.

**ไทย:** เปิด **Signal Lab** จากเมนูซ้ายในหน้าต่างเดิม ดูกราฟคลื่นเสียงจาก WAV สร้างหรือถอด ggwave แล้วเลือกภาษาแปลด้วย Gemma บนเครื่องได้ โหมดเสียงนกเป็นเสียงสังเคราะห์แทนรหัสมอร์ส ไม่ใช่การแปลเสียงนกจริง

## Video calls

Use SubSok to show translated captions from incoming video-call audio. For a browser call, select the meeting tab in **Browser tab** mode. For a desktop meeting app, select that app under **Windows audio**. Captions appear on your screen only, and SubSok does not use your microphone. Windows app-audio capture has been tested; live calls in specific meeting apps have not yet been verified.

**วิดีโอคอล:** ใช้ SubSok ทำซับแปลจากเสียงคู่สนทนาที่เล่นบนเครื่อง เลือกแท็บประชุม หรือเลือกแอปประชุมในโหมด **เสียงเครื่อง Windows** ซับขึ้นบนจอคุณเท่านั้นและไม่ใช้ไมค์ โหมดจับเสียงแอปผ่านการทดสอบแล้ว แต่ยังไม่ได้ทดสอบกับสายประชุมจริงแต่ละแอป

## Download and start
1. On this repository's **Releases** page, select the intended tagged beta.
2. Under **Assets**, download **SubSok-Windows-x64-Portable.zip**, not the auto-generated **Source code** archive. Verify it against **SHA256SUMS.txt** if downloading via automation.
3. Extract the whole ZIP and open **Start SubSok.cmd**. Keep the internet connected on first launch while the launcher downloads Python from python.org and the required packages from PyPI. No manual Python or Ollama setup is needed.
4. In **Models & settings**, select **Lite**, then click the wide **Download models** button at the bottom **once** (see the red box below). It downloads both selected models on a fresh setup: **Whisper Small** for transcription and **Gemma 4 E2B Q4** for translation. If one is already installed, it downloads only what is missing. No need to use the individual Download buttons. Plan for roughly 4 GB for initial Lite setup, including about 3.33 GB of models and the downloaded runtime. Allow additional space for extraction and download verification.
5. Try the sample clip. For tab capture, use the in-app **Install extension** guidance. The separate Chromium extension must be loaded by the user in this beta; **Windows audio** and **local file → SRT** do not need it.

## CPU or GPU processing

In **Models & settings → Compute device**, choose **CPU** (default) or **GPU · Vulkan / experimental**. CPU mode runs both Whisper speech recognition and Gemma translation on the CPU. GPU mode can accelerate Gemma on a compatible Vulkan GPU; Whisper still runs on the CPU in this beta. GPU mode does not guarantee faster captions. If it gives no noticeable benefit or does not start on your computer, use CPU mode.

**ไทย:** เลือก CPU หรือ GPU ได้ที่ **โมเดลและตั้งค่า → ประมวลผลด้วย** โหมด GPU (Vulkan) ยังเป็นโหมดทดลองและช่วยเฉพาะขั้นแปลด้วย Gemma ส่วน Whisper ยังถอดเสียงบน CPU ถ้าลองแล้วซับไม่ได้ขึ้นเร็วกว่า ใช้ CPU ต่อได้เลย

![Models & settings: the red box marks the single Download models button at the bottom](docs/subsok-download-models.png)

## Quick start in Thai
เปิด **Releases → Assets** แล้วโหลด **SubSok-Windows-x64-Portable.zip** แตกทั้งโฟลเดอร์และเปิด **Start SubSok.cmd** ครั้งแรกให้ต่ออินเทอร์เน็ตไว้เพื่อดาวน์โหลดส่วนประกอบของโปรแกรมให้เสร็จ จากนั้นเลือก **Lite** ในหน้า **โมเดลและตั้งค่า** แล้วกดปุ่ม **ดาวน์โหลดโมเดล (Download models)** แถบยาวด้านล่างที่ตีกรอบแดง **ครั้งเดียว** เพื่อโหลดทั้งโมเดลถอดเสียงและโมเดลแปลภาษา ไม่ต้องกดแยกทีละตัว พอโหลดเสร็จค่อยลองเล่นคลิปตัวอย่าง

## Live subtitle timing

Live subtitles may appear about one spoken sentence behind; the delay varies with speech pauses and processing speed.

ซับสดอาจตามเสียงพูดประมาณ 1 ประโยค ขึ้นอยู่กับช่วงหยุดพูดและความเร็วเครื่อง

## What has been checked
- Windows 11 x64 on the developer machine: Lite on CPU, Japanese and English speech to Thai captions, Windows per-process audio, and SRT output.
- The updated launcher was tested on a second Windows 11 machine: first-run runtime setup, Japanese and English sample audio to Thai, and SRT export. These are tested pairs, not the full language list.
- The portable app is unsigned. Do not turn off Windows security if a download is flagged.

See [the demo plan](DEMO-PLAN.md), **INSTALL.md**, **PRIVACY.md**, **CHANGELOG.md** and **CREDITS.txt**. The public beta ZIP does not bundle Python, Qt/PySide6, PyAV/FFmpeg or the model weights. The public beta is available to download, run and test; third-party assets retain their respective licenses.

