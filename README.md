<p align="center">
  <a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=ID-Document-Liveness-Detection-SDK-Linux"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/faceonlive-banner.svg" alt="FaceOnLive" width="288" height="100"></a>
</p>

<p align="center">
  <a href="https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=ID-Document-Liveness-Detection-SDK-Linux#doc-linux"><b>Read the docs</b></a> ·
  <a href="https://huggingface.co/FaceOnLive"><b>Try live demos</b></a> ·
  <a href="https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=ID-Document-Liveness-Detection-SDK-Linux"><b>Get a trial</b></a> ·
  <a href="https://faceonlive.com/contacts/?utm_source=github&utm_medium=readme&utm_campaign=ID-Document-Liveness-Detection-SDK-Linux"><b>Talk to us</b></a>
</p>

# ID Document Liveness Detection SDK for Linux: Fake ID and Document Forensics Checks

**Detect fake, copied and replayed ID documents on your own server.** This on-premise SDK checks whether the ID a user presents is a genuine physical document or a spoof: a photo of a screen, a printed copy or photocopy, or a genuine card with the portrait replaced. It runs fully offline, so ID images never leave your infrastructure.

> Part of the [FaceOnLive](https://faceonlive.com) on-premises identity verification SDK suite.

## What it detects

| Attack | What the fraudster does | Result |
|---|---|---|
| **Screen replay** | Shows the ID on a phone or monitor and photographs the screen | Flagged as `screen_replay` |
| **Printed copy / photocopy** | Submits a print, scan or colour copy of a real ID | Flagged as `printed_copy` |
| **Portrait replacement** | Swaps the holder's photo on an otherwise real document | Flagged as `portrait_replacement` |

Each attack type gets a score from 0 to 1, where a higher score means the attack is less likely. The overall verdict is **advisory**: `genuine`, or `suspected_attack` when any score falls below your threshold. You choose the threshold and what happens next, for example sending borderline cases to manual review.

## Features

- Screen-replay, print and photocopy ID spoof detection
- On-premises and offline; no cloud calls
- REST (Flask) and web UI (Gradio) demos included
- Online (environment-variable key) and offline (`license.txt`) activation

## Use cases

- **eKYC and remote onboarding:** screen out fake IDs before the selfie and face-match steps
- **Banks, fintech and crypto:** reduce document fraud at account opening
- **Telecom and SIM registration:** check ID images submitted through apps or agents
- **Car rental, hotels and sharing economy:** verify documents presented remotely
- **Age-restricted sales:** make sure the ID shown is a real one
- **Gig and marketplace onboarding:** vet driver, courier and seller documents

## Where it fits in an ID verification flow

1. **Read the document** (OCR, MRZ, barcode): [ID Card, Passport & Driver License Recognition SDK](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux)
2. **Check the document is genuine**: this repository
3. **Check the selfie is a live person**: [Face Liveness Detection SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux)
4. **Match the selfie to the ID portrait**: [Face Recognition SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux)

## What it does not do

Document liveness is a visual authenticity check. It does not query the issuing authority, read the NFC chip or confirm that the person holding the document is its owner. Combine it with face liveness and a face match, and keep a manual review path for borderline scores.

## FAQ

**What is ID document liveness detection?**
It tells a real, physically present ID document apart from a spoof such as a screen capture, a print or a photocopy. It is sometimes called ID liveness, document authenticity or document forensics.

**How is it different from face liveness?**
Face liveness checks that the selfie shows a live person. Document liveness checks that the ID itself is a real document. A solid eKYC flow uses both.

**Does it work offline?**
Yes. It runs on your own Linux server and supports offline licence activation.

**Can I run it on mobile or Windows?**
Yes. See the [ID Card, Passport & Driver License Recognition SDKs](https://github.com/FaceOnLive?q=ID-Card-Passport-Recognition-SDK) for Android, iOS, Flutter, Linux and Windows, which include document liveness.

**Prefer an API to hosting it?**
See the [hosted API option](https://solutions.faceonlive.si/hosted-api?utm_source=github&utm_medium=readme&utm_campaign=ID-Document-Liveness-Detection-SDK-Linux).

## Requirements

| | |
|---|---|
| OS | Linux x86-64 |
| Runtime | Python 3.8+ |
| Engine | native ID-liveness engine (included) |

## Setup

1. Get a licence key: request a trial at **[solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=ID-Document-Liveness-Detection-SDK-Linux)** or **[faceonlive.com](https://faceonlive.com/contacts/?utm_source=github&utm_medium=readme&utm_campaign=ID-Document-Liveness-Detection-SDK-Linux)**.
2. Provide the key via the `LICENSE_KEY` environment variable (online) or `license.txt` (offline).
3. Install requirements, then run a demo:
   ```bash
   python flask/app.py      # REST API
   python gradio/app.py     # web UI
   ```

## Quick start (Python)

```python
import os
from engine.header import *

# Online activation from an environment variable
set_activation(os.environ["LICENSE_KEY"].encode("utf-8"))   # setLicenseKey
init_sdk()                                                   # initSDK
```

## API reference (Python bindings → native)

| Binding | Native | Description |
|---|---|---|
| `get_deviceid()` | `getHWID` | Machine hardware ID (for offline licensing). |
| `set_activation(key)` | `setLicenseKey` | Activate the SDK. |
| `init_sdk()` | `initSDK` | Initialize the engine. |

## Related repositories

| Need | Repository |
|---|---|
| Read ID cards, passports and driver licences (OCR, MRZ) | [ID-Card-Passport-Recognition-SDK-Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux) |
| Face liveness / anti-spoofing | [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux) |
| Deepfake detection | [DeepFake-Detection-SDK-Linux](https://github.com/FaceOnLive/DeepFake-Detection-SDK-Linux) |
| Face recognition and 1:N search | [Face-Recognition-SDK-Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux) |
| Identity verification for AI agents (MCP) | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) |

## Licence and support

Requires a valid licence key. Keep `license.txt` out of version control. Questions: contact@faceonlive.com

## 📦 Full SDK download

This repository contains the source and demo code only. Download the complete SDK (engine libraries and models, with the full project structure) from the [Releases](../../releases) page and extract it over this project.
