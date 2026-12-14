# AI-Assisted Steganalysis and Digital Forensics: Claude vs StegExpose and zsteg

A three-person group project where we tested whether an AI assistant can find hidden data in images as reliably as the steganalysis tools forensic investigators already use. We built a blind test set of 20 images, 13 with hidden messages and 7 clean, and ran Claude Opus 5.5, StegExpose and zsteg on every one, keeping SHA-256 hashes and a chain of custody log throughout.

Built with Liam Huynh and Ibrahima Sow for Digital Forensics (COMP H3011) at TU Dublin in December 2026, and assessed through a technical report and a presentation.

⭐ Our lecturer posted this project on Brightspace as an "excellent" example for the class, and highlighted it to the Year Tutor, Head of Discipline and Head of School as one of three third-year mini projects that deserved recognition.

---

## 📂 Repository Structure

```
AIAssistedSteganalysis/
└── documentation/
    ├── Digital_Forensics_Report.pdf   # Group technical report, with the answer key, hashes, chain of custody log and Claude chat log
    └── CA3_Digital_Forenics.pdf       # Group presentation
```

The test images aren't included, because most of the cover pictures came from other websites. Their names, sources and SHA-256 hashes are listed in the report's appendix.

---

## 🔬 How We Tested

Each of us made part of the dataset, and the tool settings and verdict rules were fixed before any file was analysed.

- **Dataset:** 20 images (14 PNG, 6 BMP). 13 are stego files made with six tools (OpenStego, OpenPuff, Steghide, SilentEye, stego-lsb and the IICSF online tool) and 7 are clean. Two WAV files were analysed separately as an audio case study.
- **Blind testing:** a PowerShell script renamed the files File01 to File20 at random and gave them all the same timestamp. The answer key was only used for scoring once every verdict was in.
- **Verdict rules:** StegExpose flagged a file as stego above its default Fusion score of 0.2. zsteg counted only if it found readable text, an embedded file or a tool signature. Claude got the same prompt for every file in a new chat, with memory and chat search off and no passwords, hints or tool results.
- **Evidence handling:** every file was hashed with SHA-256 on download, after conversion, after renaming and after analysis, and a chain of custody log was kept in line with ISO/IEC 27037 and 27042.

---

## 📊 Results

| Method | Stego files found (of 13) | False alarms (of 7 clean) | Accuracy (of 20) |
|--------|---------------------------|---------------------------|------------------|
| Claude Opus 5.5 | 4 (30.8%) | 0 | 55% |
| StegExpose | 2 (15.4%) | 0 | 45% |
| zsteg | 2 (15.4%), plus 1 inconclusive | 0 | 40% |

- Claude scored best, but when File07 was run again in a new chat, its verdict changed from STEGO to INCONCLUSIVE, so its lead couldn't be relied on.
- 8 of the 13 stego images were missed by all three methods. Very short messages (mostly 44 to 111 bytes), passwords and tools like OpenStego, which scatters the data, made them very hard to detect.
- Some of Claude's right answers came from shaky reasoning. It estimated a 50 KB payload in File07 when the real message was 111 bytes, and its Sample Pair Analysis code gave impossible negative embedding rates for two files.
- Claude also got both audio files right, finding a "DSC2" marker in the stego one.
- All 22 files still had their original SHA-256 hashes after the analysis.

Our conclusion: AI can help pick out files worth a closer look, but its output has to be checked against tool evidence and hashes, and a clean result from any of these methods doesn't prove a file is clean.

---

## 🤖 My Part: AI-Assisted Analysis

The report's Team Contribution Statement records who did what. My role was the AI-assisted analysis:

- Made four of the stego images (File02 with stego-lsb, File03 with Steghide, File07 with OpenPuff and File10 with SilentEye) and checked that each message could be pulled back out.
- Wrote the prompt and ran Claude Opus 5.5 on all 20 images and both audio files, one new chat per file.
- Caught an upload problem on the first run: the Claude app received File01.bmp as a JPEG, which would have destroyed any hidden data. The hash didn't match, so I discarded that chat and zipped every file before uploading from then on.
- Ran three extra tests: a leading prompt on a clean image (Claude still said clean), a repeat of File07 (its verdict changed) and a check of the sources Claude named (every method it named was real and correctly attributed).
- Hashed every file before and after with PowerShell, checked the hashes Claude reported against our hash list (all 22 matched) and kept the chat log and my decision log entries.
- Wrote the Introduction, Methodology, AI-Assisted Analysis, Limitations and Best Practices sections of the report.

---

## ✅ Best Practices for Investigators

From the section of the report I wrote:

- Hash files before and after any upload or analysis, and work on copies.
- Never rely on one tool. zsteg and StegExpose didn't flag the same files.
- Treat AI output as a pointer to files worth checking, not as evidence, and keep the full chat record, including the code it ran.
- Don't upload real evidence to a public AI service, because the investigator loses control of it.
- A negative result never proves a file is clean.

---

## ⚠️ Limitations

The dataset was small and most of the messages were very short. Two of us, including me, knew the answer key while running our tests, although the prompts and settings were fixed in advance. Only one AI model was tested, with one main run per image, so the rankings could change on a different dataset.

---

## 📄 Report

The full [technical report (PDF)](documentation/Digital%20Forensics%20Report.pdf) and [presentation (PDF)](documentation/Digital%20Forensics%20Presentation.pdf) can be viewed in-repo. The report covers the literature review, the method, each tool's results, the AI evaluation, the answer key, the chain of custody log and the full Claude chat log.
