<div align="center">

<img src="VIRALITY/banner.svg" alt="VIRALITY - Know if your Reel will pop before you post" width="100%" />

<br />

[![Live Demo](https://img.shields.io/badge/LIVE%20DEMO-virality--pro.lovable.app-B6F23C?style=for-the-badge&labelColor=0B0C0E)](https://virality-pro.lovable.app)

![Built with fastn](https://img.shields.io/badge/Built%20with-fastn-0B0C0E?style=flat-square&labelColor=B6F23C&color=0B0C0E)
![Lovable](https://img.shields.io/badge/Frontend-Lovable-0B0C0E?style=flat-square&labelColor=B6F23C&color=0B0C0E)
![Google Gemini](https://img.shields.io/badge/AI-Google%20Gemini-0B0C0E?style=flat-square&logo=googlegemini&logoColor=white&labelColor=B6F23C&color=0B0C0E)
![TypeScript](https://img.shields.io/badge/TypeScript-0B0C0E?style=flat-square&logo=typescript&logoColor=3178C6)
![React](https://img.shields.io/badge/React-0B0C0E?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0B0C0E?style=flat-square&logo=tailwindcss&logoColor=06B6D4)
![TanStack Start](https://img.shields.io/badge/TanStack%20Start-0B0C0E?style=flat-square&logoColor=white)

**Build with fastn Hackathon &nbsp;/&nbsp; Team Dev.Dynamics &nbsp;/&nbsp; October 2026**

<sub>
<a href="#overview">Overview</a> &nbsp;|&nbsp;
<a href="#product-tour">Product Tour</a> &nbsp;|&nbsp;
<a href="#architecture">Architecture</a> &nbsp;|&nbsp;
<a href="#fastn-implementation">Fastn Implementation</a> &nbsp;|&nbsp;
<a href="#quick-start">Quick Start</a> &nbsp;|&nbsp;
<a href="#connect-to-fastn">Connect to Fastn</a> &nbsp;|&nbsp;
<a href="#project-status">Status</a>
</sub>

</div>

<br />

## Overview

**VIRALITY tells a creator whether a Reel, TikTok, or YouTube Short will perform before it is posted.**

Choose a platform, preview a clip, and receive a viral score, predicted views, likes, comments, and shares, a five-pillar breakdown, a retention curve against a viral benchmark, simulated audience reactions, and ranked fixes. Tick a fix and the score recalculates live.

The app runs on built-in demo data out of the box, or calls the **fastn `analyze-virality` workflow**, which can use Google Gemini for live analysis.

> **Note:** Predictions are illustrative and are not guarantees of real-world performance.

<br />

<table align="center">
  <tr>
    <td align="center" width="25%">
      <h2>~5 sec</h2>
      <sub>from upload to full report</sub>
    </td>
    <td align="center" width="25%">
      <h2>5 pillars</h2>
      <sub>hook, retention, pacing, audio/trend, emotional trigger</sub>
    </td>
    <td align="center" width="25%">
      <h2>3 platforms</h2>
      <sub>TikTok, Instagram Reels, YouTube Shorts</sub>
    </td>
    <td align="center" width="25%">
      <h2>1,000</h2>
      <sub>simulated viewers per reaction report</sub>
    </td>
  </tr>
</table>

<br />

## Product Tour

A walkthrough of the app, from first visit to an action plan.

### Step 1: Choose a platform and a video

<table>
  <tr>
    <th width="50%" align="left">Landing page</th>
    <th width="50%" align="left">Upload hub</th>
  </tr>
  <tr>
    <td><img src="VIRALITY/01-landing.png" alt="VIRALITY landing page" width="100%" /></td>
    <td><img src="VIRALITY/02-upload.png" alt="Upload hub with sample videos" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>The promise in one line, with a TikTok / Instagram Reels / YouTube Shorts switcher. The Fastn badge in the top-right opens the connection settings.</sub></td>
    <td><sub>Drop an .mp4 or .mov (up to 60 seconds), or test with a sample: Street Food Flop, Tech Gadget Unboxing, or Fitness Quick Tip.</sub></td>
  </tr>
</table>

### Step 2: Analyze and score

<table>
  <tr>
    <th width="50%" align="left">Analysis in progress</th>
    <th width="50%" align="left">Viral score and predicted reach</th>
  </tr>
  <tr>
    <td><img src="VIRALITY/03-analyzing.png" alt="Analysis progress screen" width="100%" /></td>
    <td><img src="VIRALITY/04-score.png" alt="Viral score, predicted metrics and pillar breakdown" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>Pipeline stages shown while the fastn workflow runs: extracting frames and audio, analyzing the first 3-second hook, measuring cut speed, evaluating audio trend, mapping retention, simulating sentiment, and writing the fix list.</sub></td>
    <td><sub>Headline score and verdict, predicted views, likes, comments, and shares, and the 5-pillar breakdown: hook, retention, pacing, audio/trend, emotional trigger.</sub></td>
  </tr>
</table>

### Step 3: Understand where viewers drop off

<table>
  <tr>
    <th align="left">Second-by-second retention vs. the viral benchmark</th>
  </tr>
  <tr>
    <td><img src="VIRALITY/05-retention.png" alt="Second-by-second retention chart against the viral benchmark" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>Your video (green, dotted) against the platform's viral benchmark (red, dashed), for every second of the clip. Hover any second to compare the two values.</sub></td>
  </tr>
</table>

### Step 4: Act on ranked fixes

<table>
  <tr>
    <th width="50%" align="left">Reactions and Fix and Recalculate</th>
    <th width="50%" align="left">Score after applying a fix</th>
  </tr>
  <tr>
    <td><img src="VIRALITY/06-reactions-fixes.png" alt="Reaction simulator and Fix and Recalculate panel" width="100%" /></td>
    <td><img src="VIRALITY/07-after-fix.png" alt="Dashboard after applying a fix with the boosted score" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>1,000 simulated viewers split into Excited, Curious, and Inspired, with example comments. Each fix carries a priority, a time range, and a score gain.</sub></td>
    <td><sub>Ticking a fix updates the score live (in this documented run, 79 to 88) and widens the predicted reach. The creator gets an action plan, not just a diagnosis.</sub></td>
  </tr>
</table>

<br />

## Features

| Area | Capability |
| --- | --- |
| Input | Drag and drop a video or use the file picker for a local preview |
| Samples | Three built-in clips: Street Food Flop, Tech Gadget Unboxing, Fitness Quick Tip |
| Platforms | TikTok, Instagram Reels, and YouTube Shorts |
| Analysis | Progress screen with changing analysis milestones |
| Scoring | Viral score, verdict, and predicted views, likes, comments, and shares |
| Pillars | Hook, retention, pacing, audio/trend, and emotional trigger |
| Retention | Second-by-second curve compared with a viral benchmark |
| Audience | Simulated sentiment and example comments |
| Improvement | Fix and Recalculate: tick fixes to preview a cumulative, illustrative score boost (local only, does not re-run fastn) |
| Integration | Fastn settings dialog with a built-in connection test |
| Resilience | If a workflow call fails, the app shows an error and falls back to demo data, and labels the report source (live Fastn or demo) |

<br />

## Architecture

VIRALITY is a thin Lovable frontend over a fastn workflow. The frontend posts to a fastn webhook, the workflow produces the analysis (from supplied metrics, mock mode, or Google Gemini), saves an audit record, and returns the saved record for the dashboard to render.

```mermaid
flowchart LR
    U([Creator<br/>uploads a short video]) --> L[Lovable Frontend<br/>VIRALITY web app]
    L -- "1. HTTP POST" --> W[fastn Webhook<br/>VIRALITY Analysis Webhook]
    W -- "2. route" --> F[fastn Workflow<br/>Analyze Virality, JavaScript]
    F -. "3a. live mode" .-> G[Google Gemini<br/>fastn connector, API key]
    F -- "3b. insert audit" --> D[(Video Audits DB<br/>table: video_audits)]
    D -- "saved record" --> F
    F -. "4. JSON response" .-> L
```

| Layer | Technology | Role |
| --- | --- | --- |
| Frontend | Lovable | Landing page, loading state, results dashboard, fix recalculation |
| Entry point | fastn Webhook trigger | Receives the frontend's HTTP POST and starts the workflow |
| Backend | fastn Workflow (JavaScript) | Analyze Virality: prepares data, gets metrics, saves the audit, returns JSON |
| AI | Google Gemini (fastn connector) | Generates the analysis in live mode (Gemini API key) |
| Storage | Video Audits database | Table `video_audits`: one row per audit |
| Testing | fastn Test cases and Executions | Mock test case; execution log with status and timings |

A typical run takes about 2.5 to 3 seconds per workflow execution in the documented runs.

<br />

## Fastn Implementation

How the backend is built and verified on fastn.

<table>
  <tr>
    <th align="left">Workflow editor: Analyze Virality</th>
  </tr>
  <tr>
    <td><img src="VIRALITY/fastn-1-workflow.png" alt="fastn workflow editor showing analyze-virality.js and executions" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>Left: name and slug (<code>analyze-virality</code>). Centre: JavaScript code (<code>analyze-virality.js</code>). Right: executions, all Completed with HTTP 200, about 2.5 to 3 s each.</sub></td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%" align="left">Webhook trigger</th>
    <th width="50%" align="left">Test cases</th>
  </tr>
  <tr>
    <td align="center"><img src="VIRALITY/fastn-2-webhook.png" alt="fastn webhook trigger statistics" width="80%" /></td>
    <td align="center"><img src="VIRALITY/fastn-3-test-cases.png" alt="fastn test cases showing tc_mock_test passing" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>Created Oct 16, 2026. Last 7 days: 1 received, 1 succeeded, 0 failed. The route <i>Analyze Virality</i> processed 1.</sub></td>
    <td><sub><code>tc_mock_test</code>: 1 pass, 0 fail. Mock mode checks the pipeline without spending credits.</sub></td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%" align="left">Google Gemini connection</th>
    <th width="50%" align="left">Sequence view</th>
  </tr>
  <tr>
    <td><img src="VIRALITY/fastn-4-gemini.png" alt="Google Gemini connection in fastn" width="100%" /></td>
    <td><img src="VIRALITY/fastn-5-sequence.png" alt="fastn sequence view of the workflow" width="100%" /></td>
  </tr>
  <tr>
    <td><sub>Connection <i>Virality</i>: Active, Gemini API key, account-level scope, created Oct 17, 2026. Last used: Never (testing used mock mode).</sub></td>
    <td><sub>Receive analysis, then Store report (insert audit, saved record returns), then Acknowledge (confirmation to the caller).</sub></td>
  </tr>
</table>

### What the workflow does

- Reads `ctx.input`; accepts `video_url` or `videoUrl`; `platform` defaults to `tiktok`; `use_mock` turns on mock mode.
- Uses pre-made metrics if they are supplied; otherwise calls Google Gemini.
- Saves the audit (score, predicted views, pillar scores, reactions, comments, fixes, retention curve) to `video_audits` and returns the saved record.

<br />

## Project Status

Snapshot from the project documentation (October 2026).

| Working | Next | Roadmap |
| --- | --- | --- |
| Frontend to webhook to workflow to response, with 1 received and 1 succeeded (HTTP 200) | Validate live Gemini analysis (not yet called, credits are limited) | History dashboard |
| Mock test case passes | Review the flagged step ("err: 1") in executions | TikTok and Shorts benchmarks |
| Results dashboard, retention chart, reactions, and Fix and Recalculate | | A/B comparison |

<br />

## Quick Start

**Requirements:** Node.js with npm, or Bun. An internet connection is needed for the sample clips (hosted on Mixkit) and for Fastn calls.

```sh
# Bun
bun install
bun run dev

# npm
npm install
npm run dev
```

Open the address printed by the dev server (default Vite port for this project: `8080`). Or try the hosted version at **[virality-pro.lovable.app](https://virality-pro.lovable.app)**.

**Using the demo**

1. Choose a platform.
2. Select a sample clip, or choose or drop in a video file.
3. Click **Predict virality**.
4. Review the report. Tick suggested fixes to see their cumulative score boost, or click **New analysis** to start over.

With no Fastn endpoint configured, analysis uses deterministic built-in demo data based on the video title and platform.

<br />

## Connect to Fastn

This repository contains no workspace URL, API key, or Space ID. Each user enters their own permitted Fastn connection details in the app.

1. Click **Fastn** in the top-right corner.
2. Enter the **Workflow Endpoint URL** from the workflow's Integrate / Contract tab.
3. Enter an **API Key / Auth Token** from Fastn Settings > API Keys, or from the Integrate panel.
4. Enter the **Space ID** for live calls. It appears in the flow-builder URL or in the request headers of the Integrate panel.
5. Click **Test connection**. A success response confirms the endpoint answered (the test uses `use_mock: true`).
6. Keep **use_mock** on to use the workflow's mock path. Turn it off for a live run; live runs may consume Fastn credits.
7. Click **Save**, then analyze a sample clip.

**Request headers.** The server-side proxy sends `Authorization: Bearer <token>` and `x-fastn-api-key`. Keys beginning with `fsk_test_` also add `X-fastn-Test-Mode: true`. When supplied, the Space ID is sent as `x-fastn-space-id`. A missing token is rejected before any request is sent, and Fastn authorization errors are shown in the app.

> **Security:** The API key is stored in this browser's local storage, not in source files or shared project settings. Do not save it in a public or shared browser, and never commit credentials to the repository. Settings are per-browser and must be re-entered on another browser or device.

<details>
<summary><b>Fastn API reference (request and response)</b></summary>

<br />

**Workflow slug:** `analyze-virality`

**Request**

| Field | Type | Description |
| --- | --- | --- |
| `title` | string | Video title (the file name without extension for a local upload) |
| `platform` | string | One of `tiktok`, `instagram`, `youtube` |
| `use_mock` | boolean | Whether the workflow should use its mock path |
| `video_url` | string | URL for the workflow to analyze (see [Known Limitations](#known-limitations)) |

**Response**

The normalizer accepts a full response or one nested under `data`. It reads fields such as `viral_score` or `score`, `verdict`, `predicted_metrics`, `pillar_scores`, `retention_curve`, `reaction_simulator`, and `actionable_fixes` or `fixes`. Missing optional sections are filled with demo values so the report always renders completely.

</details>

<br />

## Known Limitations

- **Local uploads are preview-only.** A file you upload is played in the browser but is **not uploaded or transmitted to Fastn**. For a local upload, the app sends the Tech Gadget Unboxing sample URL as `video_url`. Choosing a sample clip sends that sample's URL.
- Analyzing the actual uploaded file with Fastn would require an upload and storage flow that gives Fastn a reachable video URL.
- Fix and Recalculate is a local, illustrative preview and does not re-run the Fastn workflow.
- Live Gemini analysis has not yet been validated (see [Project Status](#project-status)).

<br />

## Project Structure

```text
src/
  components/virality/
    Dashboard.tsx        Prediction report and Fix and Recalculate controls
    SettingsModal.tsx    Fastn settings, connection test, browser-local storage
  lib/
    fastn.functions.ts   Server-side Fastn request proxy and validation
    virality.ts          Types, sample clips, demo generator, response mapping
  routes/
    __root.tsx           App shell, document metadata, notifications
    index.tsx            Upload hub and upload > analysis > report flow
  styles.css             Global styles and design tokens
  test/                  Vitest tests
VIRALITY/                Banner, screenshots, and fastn implementation figures
```

| Layer | Technology |
| --- | --- |
| Framework | TanStack Start (routing and server functions) |
| UI | React, TypeScript |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Components | shadcn/ui, Radix UI |
| Testing | Vitest |

**Scripts**

| Command | Purpose |
| --- | --- |
| `bun run dev` / `npm run dev` | Start the local development server |
| `bun run test` / `npm test` | Run the Vitest test suite |
| `bun run build` / `npm run build` | Create a production build |
| `bun run lint` / `npm run lint` | Run ESLint |

<br />

## Troubleshooting

<details>
<summary><b>Fastn rejects the request</b></summary>

Check the endpoint, API key, and Space ID. The Space ID is required for live calls. Keys beginning with `fsk_test_` are automatically marked as test mode.

</details>

<details>
<summary><b>Demo data appears instead of a live report</b></summary>

Confirm the endpoint is saved and the connection test succeeds. If the workflow call fails, the app deliberately falls back to demo data and shows an error.

</details>

<details>
<summary><b>Sample clip does not play</b></summary>

Check your internet connection. The sample videos are hosted externally on Mixkit.

</details>

<details>
<summary><b>My uploaded video is not analyzed by Fastn</b></summary>

This is a known limitation: local uploads are preview-only. See [Known Limitations](#known-limitations).

</details>

<details>
<summary><b>Fastn settings disappeared</b></summary>

Settings are stored in the current browser's local storage. Re-enter them in another browser or on another device.

</details>

<br />

---

<div align="center">

**VIRALITY** &nbsp;/&nbsp; Built with fastn, Lovable, and Google Gemini
<br />
Team Dev.Dynamics &nbsp;/&nbsp; Build with fastn Hackathon, October 2026

<sub>Keep Fastn credentials out of source control. If a key is ever committed by mistake, rotate it immediately in Fastn Settings.</sub>

</div>

## Contributors

<table align="center">
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/aemi6296-crypto">
        <img src="https://github.com/aemi6296-crypto.png?size=200" width="110" alt="Aiman Ali" />
      </a>
      <br /><br />
      <b>Aiman Ali</b>
      <br />
      <sub>Developer</sub>
      <br /><br />
      <a href="https://github.com/aemi6296-crypto">
        <img src="https://img.shields.io/badge/GitHub-aemi6296--crypto-0B0C0E?style=flat-square&logo=github&logoColor=white&labelColor=2F7BFF" alt="aemi6296-crypto on GitHub" />
      </a>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/imtisal-zainab-hashmi">
        <img src="https://github.com/imtisal-zainab-hashmi.png?size=200" width="110" alt="Syeda Imtisal Zainab Hashmi" />
      </a>
      <br /><br />
      <b>Syeda Imtisal Zainab Hashmi</b>
      <br />
      <sub>Developer</sub>
      <br /><br />
      <a href="https://github.com/imtisal-zainab-hashmi">
        <img src="https://img.shields.io/badge/GitHub-imtisal--zainab--hashmi-0B0C0E?style=flat-square&logo=github&logoColor=white&labelColor=2F7BFF" alt="imtisal-zainab-hashmi on GitHub" />
      </a>
    </td>
  </tr>
</table>

## Contributors

<p align="center">
  <img src="docs/images/contributors.svg" alt="Contributors: Aiman Ali and Syeda Imtisal Zainab Hashmi" width="100%" />
  <br />
  <a href="https://github.com/aemi6296-crypto">@aemi6296-crypto</a> &nbsp;|&nbsp; <a href="https://github.com/imtisal-zainab-hashmi">@imtisal-zainab-hashmi</a>
</p>

<div align="center">

**VIRALITY** &nbsp;/&nbsp; Built with fastn, Lovable, and Google Gemini
<br />
Team Dev.Dynamics &nbsp;/&nbsp; Build with fastn Hackathon, October 2026

<sub>Keep Fastn credentials out of source control. If a key is ever committed by mistake, rotate it immediately in Fastn Settings.</sub>

</div>
