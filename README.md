# Crosswalk

A local inventory agent that learns supplier columns, catches duplicate stock and holds uncertain rows for review before export.

[Open Crosswalk](https://winterlabs.srv1165436.hstgr.cloud/crosswalk/) · [Watch the 58-second film](https://winterlabs.srv1165436.hstgr.cloud/crosswalk/watch.html) · [Read the project notes](projects/crosswalk/README.md)

[![Crosswalk film poster](projects/crosswalk/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/crosswalk/watch.html)

Built for [Zyrelyx Global AI Hackathon](https://zyrelyx-global-ai-hackathon.devpost.com/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/crosswalk/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/crosswalk/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py crosswalk
```

To test the hosted app and film playback, run `python test/flows.py crosswalk --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/crosswalk/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/projects/crosswalk/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/motion/crosswalk) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/crosswalk.mp4) or read the [captions](projects/crosswalk/captions.vtt). The film’s SHA-256 digest is `f184a21fa6ff8cb2a977846b50730be8ebee82dbf3b164346afdc23c6374ea32`.
