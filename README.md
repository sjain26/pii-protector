# pii-protector

PII (Personally Identifiable Information) detection for English, Hindi and Hinglish text. Regex patterns with checksums find structured IDs; a multilingual model finds names, companies and addresses.

[![PyPI version](https://img.shields.io/pypi/v/pii-protector.svg)](https://pypi.org/project/pii-protector/)
[![Python](https://img.shields.io/pypi/pyversions/pii-protector.svg)](https://pypi.org/project/pii-protector/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Note on this repository:** This is the **community hub** for `pii-protector` — the place to report bugs, ask questions, and request features. The library's source code is not hosted here. To use the library, install it from PyPI (below).

---

## Installation

```bash
# Regex layer only — zero dependencies, works out of the box
pip install pii-protector

# + PII model: English, Hindi, Hinglish (ONNX Runtime)
pip install "pii-protector[transformers]"

# + Presidio / spaCy names, without the PII model
pip install "pii-protector[presidio]"
```

The first run downloads the PII model (1.1 GB). **The model is free for non-commercial
use only; commercial use needs the author's written permission.** Regex only
(`use_pii_model=False`) is MIT.

## Quick start

```python
from pii_detector import AdvancedPIIDetector

detector = AdvancedPIIDetector()

text = "My name is Rahul Sharma, email rahul@example.com, PAN ABCDE1234F"
for hit in detector.detect(text):
    print(hit["entity_type"], "->", hit["text"], f"({hit['score']:.2f})")
```

```
NAME  -> Rahul Sharma (1.00)
EMAIL -> rahul@example.com (0.95)
PAN   -> ABCDE1234F (0.95)
```

> The import module is `pii_detector` (the PyPI/distribution name is `pii-protector`).

## Command line

```bash
echo "Contact test@mail.com or Aadhaar 1234 5678 9012" | pii-detect
```

## Architecture

```
Regex       always runs                                      ~2 ms
PII model   English, Hindi, Hinglish; reads every text       ~104 ms on CPU
Presidio    only when the PII model is not loaded, or on request
```

## What it detects

Emails, phone numbers, credit cards, and a broad set of **India-specific** (PAN, Aadhaar, mobile) and **North America** identifiers, plus API secrets, cloud-provider keys, and more — with an optional model for names, organizations, and addresses.

---

## 🐛 Found a bug? 💡 Have an idea?

This repo exists so the community can help make `pii-protector` better:

- **Report a bug / detection error** → [open a Bug report](https://github.com/sjain26/pii-protector/issues/new?template=bug_report.yml)
- **Request a feature or a new PII type** → [open a Feature request](https://github.com/sjain26/pii-protector/issues/new?template=feature_request.yml)
- **Ask a question / share an idea** → [Discussions](https://github.com/sjain26/pii-protector/discussions)
- **Report a security/privacy issue** → see [SECURITY.md](SECURITY.md) (please don't open a public issue)

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to write a report that gets fixed fast.

## License

Code: [MIT](LICENSE) © tensoryug. PII model: CC BY-NC 4.0, commercial use only with written permission.
