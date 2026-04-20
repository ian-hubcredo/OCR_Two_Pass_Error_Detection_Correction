# OCR Error Detection and Correction

## Overview

A two-pass packaging OCR error detection and correction workflow using OpenAI GPT-5.2. The first pass analyzes a packaging image to extract all text and detect spelling, grammar, spacing, punctuation, and consistency errors. The second pass takes the detected errors and original text, then generates a fully corrected version of the text with all errors fixed. The workflow also has Gemini-based alternatives available (currently disabled). It outputs a complete analysis summary with original text, corrected text, all detected errors, and error counts by type.

## How It Works

```
Form (upload image) -> GPT-5.2 Pass 1 (extract text + detect all errors) -> Parse errors + build correction prompt -> GPT-5.2 Pass 2 (apply all corrections to text) -> Format final output (original text, corrected text, error summary)
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Form Trigger\nUpload Image"] --> B["GPT-5.2\nPass 1: Detect Errors"]
    B --> C["Code\nParse Errors +\nBuild Correction Prompt"]
    C --> D["GPT-5.2\nPass 2: Apply Corrections"]
    D --> E["Code\nFormat Final Output\n(Original + Corrected +\nError Summary)"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style C fill:#3D5A80,color:#fff
    style D fill:#4A6D7C,color:#fff
    style E fill:#274C36,color:#fff
```

## Integrations

- **OpenAI (GPT-5.2)** - Image analysis, error detection, and text correction
- **Google Gemini (3 Pro Preview)** - Alternative models available (currently disabled)

## Setup

1. Import `OCR_Error_Detection_and_Correction.json` into your n8n instance.
2. Configure OpenAI credentials.
3. Optionally enable Gemini nodes as alternatives to GPT-5.2.
4. Activate and submit the form with a packaging image.
