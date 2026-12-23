<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1120,50:1e3a8a,100:f59e0b&height=210&section=header&text=TDS%20Night%20Chart&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Deterministic%20Bitmap%20Tooltip%20Revenue%20Extraction%20Report&descAlignY=60&descSize=17&animation=fadeIn" width="100%" alt="tds-night-chart Banner" />
  <p>
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=3000&pause=1000&color=FBBF24&center=true&vCenter=true&width=760&height=34&lines=Deterministic+5x7+Bitmap+PNG+Tooltip+Revenue+Decoding;Zero-OCR+Pixel-Exact+Verification+Cross-Checked+on+Y-Axis;Sanitized+Playwright+Automation+Audit+and+JSON+Report" alt="Animated Highlights" />
  </p>


  <br />

  <!-- Tech Stack / Artifact Badges -->
  <p>
    <img src="https://img.shields.io/badge/Assignment%20ID-0d882995a40a99090a7641bf-0B1120?style=for-the-badge&logo=databricks&logoColor=F59E0B" alt="Assignment ID" />
    <img src="https://img.shields.io/badge/Playwright-Headless%20Chrome-1E3A8A?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright" />
    <img src="https://img.shields.io/badge/Python-5x7%20Bitmap%20Decoder-2563EB?style=for-the-badge&logo=python&logoColor=white" alt="Python Bitmap Decoder" />
    <img src="https://img.shields.io/badge/Data%20Points-12%20Verified-F59E0B?style=for-the-badge&logo=json&logoColor=black" alt="12 Data Points" />
    <img src="https://img.shields.io/badge/Accuracy-Zero%20OCR%20Guesswork-10B981?style=for-the-badge" alt="Zero OCR Guesswork" />
  </p>

  <!-- GitHub Dynamic Badges -->
  <p>
    <img src="https://img.shields.io/github/stars/j-pushkaraj/tds-night-chart?style=for-the-badge&color=0b1120&logo=github" alt="GitHub Stars" />
    <img src="https://img.shields.io/github/forks/j-pushkaraj/tds-night-chart?style=for-the-badge&color=1e3a8a&logo=github" alt="GitHub Forks" />
    <img src="https://img.shields.io/github/repo-size/j-pushkaraj/tds-night-chart?style=for-the-badge&color=d97706" alt="Repo Size" />
    <img src="https://img.shields.io/github/last-commit/j-pushkaraj/tds-night-chart?style=for-the-badge&color=f59e0b" alt="Last Commit" />
  </p>

  <!-- Quick Anchor Nav Bar -->
  <p>
    <a href="#overview"><strong>Overview</strong></a> •
    <a href="#features"><strong>Highlights</strong></a> •
    <a href="#architecture"><strong>Pipeline</strong></a> •
    <a href="#tech-stack"><strong>Methodology Stack</strong></a> •
    <a href="#getting-started"><strong>Verification</strong></a> •
    <a href="#structure"><strong>Structure</strong></a> •
    <a href="#extracted-data"><strong>Extracted Data</strong></a>
  </p>
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="overview"></a>
## 🌟 Overview

**Night Chart Revenue Report (`tds-night-chart`)** is the verified data artifact and automated extraction documentation for **Assignment ID `0d882995a40a99090a7641bf`** (TDS GA6 Night Chart Challenge).

All **12 exact whole-dollar integer revenue values (`D01`–`D12`)** were deterministically decoded in Python directly from the chart's embedded `data:image/png;base64,...` 5×7 bitmap tooltip PNGs and cross-verified against Y-axis buckets — achieving **zero OCR guesswork** and strict output sanitization.

- **Assignment ID:** `0d882995a40a99090a7641bf`
- **Data Points Extracted:** `12` (`D01` – `D12`)
- **Total Revenue (12-Day Sum):** `$755,425` (`Avg: $62,952.08` • `Min: $28,764` on `D11` • `Max: $97,413` on `D01`)
- **Repository Artifacts:** `report.json`, `extract.txt`, `README.md`

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="features"></a>
## ✨ Extraction Highlights

| Pillar | Detail |
| :--- | :--- |
| ⏱️ **Automated Window Polling** | Polls the GA6 night-chart status endpoint every 30 seconds until an active chart release window opens. |
| 🌐 **Headless DOM & Tooltip Capture** | Drives headless Chrome via **Playwright** to capture DOM scripts, SVG/Canvas render state, and embedded point tooltip definitions. |
| 🧩 **Deterministic 5×7 Bitmap Decoding** | Parses `label`, `bucket`, and base64-encoded PNG tooltip payloads and decodes every 5×7 pixel glyph deterministically in Python with zero OCR ambiguity. |
| ✅ **Bucket Cross-Verification & Fallback** | Validates every decoded integer against its Y-axis bucket, retaining a Gemini multimodal vision + code execution fallback if chart rendering ever changes. |
| 🔒 **Strict Output Sanitization** | Strips all credentials, auth tokens, sign-in links, and emails before committing `report.json`, `extract.txt`, and `README.md`. |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="architecture"></a>
## 🏗️ Extraction Pipeline Architecture

```mermaid
flowchart LR
    Poll["1. Status Poller\n(30s Interval Window Check)"]
    Browser["2. Headless Chrome\n(Playwright DOM & Tooltip Capture)"]
    Parse["3. Point Parser\n(label, bucket, base64 PNG)"]
    Decode["4. Python 5x7 Bitmap Decoder\n(Deterministic Pixel Matching)"]
    Verify{"Y-Axis Bucket\nCross-Check"}
    Fallback["Gemini Multimodal Vision\n+ Code Execution Fallback"]
    Sanitize["5. Sanitizer\n(Strip Tokens, Emails & Links)"]
    Artifacts[("Committed Artifacts\nreport.json / extract.txt / README.md")]

    Poll -->|Window Open| Browser
    Browser --> Parse
    Parse --> Decode
    Decode --> Verify
    Verify -->|Format Changed| Fallback
    Fallback --> Sanitize
    Verify -->|12/12 Exact Match| Sanitize
    Sanitize --> Artifacts

    style Poll fill:#0f172a,stroke:#1e3a8a,stroke-width:2px,color:#f8fafc
    style Browser fill:#1e3a8a,stroke:#3b82f6,stroke-width:2px,color:#ffffff
    style Parse fill:#eff6ff,stroke:#1e3a8a,stroke-width:2px,color:#0f172a
    style Decode fill:#fef3c7,stroke:#f59e0b,stroke-width:2px,color:#78350f
    style Verify fill:#fffbeb,stroke:#d97706,stroke-width:2px,color:#78350f
    style Fallback fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px,color:#3b0764
    style Sanitize fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#065f46
    style Artifacts fill:#0b1120,stroke:#f59e0b,stroke-width:2px,color:#fef3c7
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="tech-stack"></a>
## 🛠️ Methodology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Browser Automation** | ![Playwright](https://img.shields.io/badge/Playwright-Headless%20Chrome-1E3A8A?style=flat-square&logo=playwright&logoColor=white) | Active-window page loading and DOM/Canvas/SVG/tooltip extraction |
| **Deterministic Decoder** | ![Python](https://img.shields.io/badge/Python-5x7%20Bitmap%20PNG-2563EB?style=flat-square&logo=python&logoColor=white) | Base64 PNG decoding and exact integer glyph reconstruction |
| **Fallback Verification** | ![Google Gemini](https://img.shields.io/badge/Google%20Gemini-Multimodal%20Fallback-4285F4?style=flat-square&logo=googlegemini&logoColor=white) | Resilience fallback with vision + code execution if chart format changes |
| **Artifact Format** | ![JSON](https://img.shields.io/badge/JSON-report.json-F59E0B?style=flat-square&logo=json&logoColor=black) ![Markdown](https://img.shields.io/badge/Markdown-Audit%20Docs-0B1120?style=flat-square&logo=markdown&logoColor=white) | Machine-verifiable output schema and sanitized run provenance |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="getting-started"></a>
## 🚀 Quick Inspection & Verification

Clone the repository and validate the integrity of `report.json` locally using Python:

```bash
git clone https://github.com/j-pushkaraj/tds-night-chart.git
cd tds-night-chart

# Validate JSON schema, data point count, and summary metrics
python3 -c '
import json
data = json.load(open("report.json"))
vals = data["values"]
print("Assignment:", data["assignment"])
print("Points:", len(vals))
print("Total: $%s | Min: $%s | Max: $%s" % (f"{sum(vals.values()):,}", f"{min(vals.values()):,}", f"{max(vals.values()):,}"))
'
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="structure"></a>
## 📂 Repository Structure

```text
tds-night-chart/
├── report.json     # Verified JSON report with Assignment ID and 12 whole-dollar values (D01–D12)
├── extract.txt     # 5-step automated extraction workflow & sanitized execution notes
└── README.md       # Executive documentation, pipeline diagram & verified revenue table
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="extracted-data"></a>
## 📊 Extracted Revenue Data (`report.json`)

<details open>
<summary><strong>Verified 12-Point Revenue Dataset (Assignment <code>0d882995a40a99090a7641bf</code>)</strong></summary>

| Day Key | Extracted Revenue (USD) | Relative Share |
| :---: | :---: | :--- |
| **`D01`** | **`$97,413`** *(Peak)* | `████████████████████` 100% |
| **`D02`** | `$50,104` | `██████████` 51% |
| **`D03`** | `$61,520` | `█████████████` 63% |
| **`D04`** | `$89,430` | `██████████████████` 92% |
| **`D05`** | `$78,628` | `████████████████` 81% |
| **`D06`** | `$58,402` | `████████████` 60% |
| **`D07`** | `$64,265` | `█████████████` 66% |
| **`D08`** | `$53,483` | `███████████` 55% |
| **`D09`** | `$55,456` | `███████████` 57% |
| **`D10`** | `$36,529` | `███████` 37% |
| **`D11`** | **`$28,764`** *(Low)* | `██████` 30% |
| **`D12`** | `$81,431` | `█████████████████` 84% |

**Summary Metrics:** Count = `12` • Sum = `$755,425` • Mean = `$62,952.08` • Median = `$59,961`

</details>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

## 👤 Author

<div align="center">
  <strong>Pushkaraj Joshi</strong><br />
  <a href="https://github.com/j-pushkaraj">
    <img src="https://img.shields.io/badge/GitHub-j--pushkaraj-1e3a8a?style=for-the-badge&logo=github&logoColor=white" alt="Pushkaraj Joshi GitHub" />
  </a>

  <br /><br />
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1120,50:1e3a8a,100:f59e0b&height=110&section=footer" width="100%" alt="tds-night-chart Footer" />
</div>
