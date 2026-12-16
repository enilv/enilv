# Hi, I'm Junghyo Lee (enilv)

iOS developer building small, focused tools — mostly utilities that remove everyday friction, increasingly with on-device AI. I run two live services and maintain the open-source libraries behind them.

## Live services

### [1daytools.com](https://www.1daytools.com) — free online tools, no login
A growing collection of web utilities for everyday tasks. Everything runs in the browser: files are converted, recorded, and calculated locally, with nothing uploaded to a server and no account required.

- **Productivity & utilities** — SecureConvert Studio (image/video conversion and compression in-browser), Image to PDF, Private Screen Recorder, YouTube Thumbnail Downloader with color analysis, QR Studio for branded QR codes, unit and speed visualizers that compare values against real-world objects, SVG Sketchpad, and Focus Dive, a Pomodoro timer with ambient sounds.
- **Finance & daily life** — a car ownership cost calculator that includes insurance, fuel, repairs, and depreciation; a compound interest visualizer; and a caffeine tracker that models half-life decay against sleep quality.
- **Fun & fortune** — zodiac and lotto fortune tools, an AI pet mind reader, Perfect Circle, Typing Battle, a Korean keyboard trainer, and an LED board maker.

New tools are added continuously, each built around one clear job.

### [nanacocohouse.com](https://nanacocohouse.com) — a pet memory archive
A service for recording a pet's time: a memory archive where owners keep the everyday moments of life with their animals. Currently being grown on Vercel, with plans to expand it into a fuller record of a pet's life — photos, milestones, and the small days in between.

## Open source

### [screen-recorder](https://github.com/enilv/screen-recorder)
Dependency-free screen recording for the browser: system audio + mic mixing, webcam overlay, and careful handling of the parts that usually go wrong in production — cancelled screen pickers, the browser's "Stop sharing" button, late permission prompts, interrupted or empty recordings, and MP4/WebM container differences. TypeScript core with a React hook, no runtime dependencies. Powers the 1daytools screen recorder.

### [AgentDocCore](https://github.com/enilv/AgentDocCore)
On-device PDF and text search with cited answers for iOS and macOS. Ask a question about your local documents and get an answer with source passages — or an explicit refusal when evidence is insufficient. The default engine works fully offline; Apple Foundation Models can optionally rephrase a selected passage on device. Input limits, secret-scanning gates, and an extensive test suite are built in. Swift Package, developer preview (iOS/macOS 26+).

## What I care about

- **Reliability over features.** Edge cases, failure paths, and upgrade compatibility get as much attention as the happy path.
- **Privacy by architecture.** If a tool can run on-device or in-browser without uploading, it should.
- **Small tools, done well.** One clear job per tool, no accounts or tracking unless the tool truly needs them.

## Contact

- Web: [1daytools.com](https://www.1daytools.com)
- Email: contact@1daytools.com
