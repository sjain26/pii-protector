# Changelog

All notable changes to `pii-protector` are documented here.

## [3.0.1]

No code changes. First release published from GitHub Actions with PyPI
provenance, so each file on PyPI shows the repository and commit it was built from.

## [3.0.0]

### Changed
- **New default PII model:** `jainsatyam26/pii-protector-mdeberta-v3` (English,
  Hindi, Hinglish). The first run downloads 1.1 GB. Licence: CC BY-NC 4.0,
  commercial use only with the author's written permission.
- **The model reads every text.** Before, texts that regex was sure about skipped
  the models. Pass `enable_early_stop=True` to skip it again.
- **Presidio is automatic.** It runs only when the PII model is not loaded. Use
  `use_presidio=True` or `pii-detect --presidio` to run both.
- IDs whose exact type is not known are reported as `ID_NUMBER`, `ACCOUNT_NUMBER`
  or `VEHICLE_ID`.

### Removed
- The models `pii-ner-onnx` and `pii-detector-onnx` are no longer used.
- The `TRANSFORMER_MODEL_NAME` and `PII_MODEL_NAME` environment variables are
  ignored. Use `pii_model=` and `transformer_model=` instead.
- There is no default NER model. `use_transformers=True` needs `transformer_model=`.

### Benchmark (F1 on 1,400 texts, CPU, 2.4.1 → 3.0.0 default)
- All texts: 0.58 → 0.93; Hindi: 0.19 → 0.87; time per text: 216 → 104 ms.
- ai4privacy 400k, not used in training: 0.66 → 0.74. The other texts share
  their sources with the training data.

## [2.5.0]

### Added
- **Context words in English, Hinglish and Hindi.** A word near a number now
  decides its type: "khata number 50100234567890", "मेरा आधार नंबर ...",
  "... mera VID hai", "पासपोर्ट नंबर M1234567". Covers Aadhaar, VID, ABHA, UAN, bank
  account, IFSC, card, IMEI, passport, voter ID, driving licence, PIN code, NHS
  and ABA routing numbers. A nearer word such as "order" or "ticket" blocks it.
- **Optional Hindi / Hinglish model**, `jainsatyam26/pii-protector-mdeberta-v3`.
  Set it with `pii_model=` or the new `pii-detect --pii-model NAME`. The default
  models are unchanged. Licence: CC BY-NC 4.0, commercial use only with the
  author's written permission.
- New broad types from that model only: `ID_NUMBER`, `ACCOUNT_NUMBER`, `VEHICLE_ID`.

### Fixed
- **Aadhaar VID half masked.** In "Aadhaar 9131 2478 5520 8164" only the first 12
  digits were reported, as `AADHAAR`. All 16 are now one `AADHAAR_VID`.
- **Card number read as Aadhaar.** The first 12 digits of a 16-digit number are no
  longer reported as `AADHAAR`.
- **Aadhaar written with dashes** (2345-6789-0124) was missed.
- **IMEI read as a phone number** when the text said "phone" or "device".

### Docs
- The README now lists the model licences. The default PII model is
  non-commercial (CC BY-NC-ND 4.0); this was not stated before.

### Benchmark (F1 on 1,400 texts, CPU)
- Default models: 0.58, 216 ms per text.
- Optional model + regex: 0.93, 126 ms per text. Most of these texts share their
  sources with its training data; on ai4privacy 400k, which does not, 0.66 → 0.74.

## [2.4.1]

Fixes found by benchmarking 2.4.0 against 2.3.0 on the ai4privacy English
validation set and a synthetic Indian PII set.

### Fixed
- **Models skipped too often.** One confident regex hit (for example a BIC code)
  made the detector skip the NER and PII models for the whole text, so a number
  regex could not place ("Social: 710 84 0300") was missed. A text that still
  holds an unplaced ID-like number now always goes to the models.
- **Bank account read as Aadhaar.** A 12-digit account number that passes the
  Aadhaar checksum by chance (1 in 10) no longer overrides an "Account number"
  label.
- **Driving licence read as IBAN.** An IBAN must now have the right length for
  its country, so other IDs that pass mod-97 by chance are not reported as IBAN.
- **Mobile number inside a longer code.** A 10-digit Indian mobile number is no
  longer reported when letters sit right before or after it
  ("US6043659411UMU0610").

### Benchmark (typed F1, 2.3.0 → 2.4.1)
- India synthetic, regex only: 0.775 → 0.936; all layers: 0.677 → 0.882.
- ai4privacy English, regex only: 0.328 → 0.325; all layers: 0.640 → 0.645.

## [2.4.0]

### Added
- **17 new PII types.**
  - India: `AADHAAR_VID`, `ABHA_NUMBER`, `ABHA_ADDRESS`, `CIN`, `TAN`,
    `VEHICLE_REG_IN` (incl. Bharat series), `UDYAM_REG`.
  - Financial: `IBAN`, `SWIFT_BIC`, `US_ROUTING_NUMBER`, `CRYPTO_WALLET` (BTC, ETH).
  - UK: `UK_NINO`, `UK_NHS_NUMBER`.
  - Device / location: `IMEI`, `MAC_ADDRESS`, `IPV6_ADDRESS`, `GPS_COORDINATES`.
- **Checksum validation** for GSTIN (mod-36), IBAN (mod-97), ABA routing,
  NHS (mod-11), IMEI (Luhn) and Bitcoin addresses (base58check / bech32), so
  these are reported without a keyword and look-alikes are not.
- **Long text is scanned whole.** Text over `max_text_length` is scanned in
  overlapping windows instead of being cut off, which silently missed PII.

### Changed
- **GSTIN**: state code and check character are verified; "GST No:" style labels
  are recognised. With a GST keyword nearby a bad check character is still reported.
- **IFSC**: without a keyword only known bank codes are reported; "IFSC Code:"
  labels are recognised.
- **Risk score**: Aadhaar, Aadhaar VID, PAN, Indian passport/bank account/voter
  ID/driving licence, ABHA, IBAN, SIN, NINO and NHS numbers now count as
  high-value PII (10 points, was 3).
- **Credit cards**: the Luhn check now applies to formatted numbers too.
- A regex match confirmed by checksum, issuer format or keyword now beats a
  model's guess on the same span.

### Fixed
- **False positives from a global case-insensitive flag.** All patterns were
  compiled with `IGNORECASE`, so `[A-Z]` matched lower case: "Regards, thanks for
  everything" was a NAME, "order abc1234567" a VOTER_ID.
- **US phone numbers** with area codes starting 6–9 (e.g. 917-555-1234) were missed.
- **PANs ending in X, Y or Z** were rejected; the last character is a check letter.
- **Import side effects**: importing the package silenced all warnings in the
  host application and configured the root logger. Per-call timing logs are now DEBUG.
- **Model entity text** carried tokenizer spacing and punctuation (`' Infosys,'`);
  spans are now taken from the input and trimmed.
- **Field labels as entities**: "Aadhaar", "DOB", "IFSC", "NHS" were reported as
  ORGANIZATION by spaCy / the NER model.
- The `config` constructor argument was only partly applied; `confidence_threshold=0.0`
  was ignored; `pii-detect --file` failed on non-ASCII files on Windows.

## [2.3.0]

### Performance
- **Hardware-aware ONNX runtime selection.** The loader now picks the ONNX
  weight file and execution provider per device instead of always loading fp16.
  FP16 has no native kernels on x86 CPU, so onnxruntime runs an fp16 graph by
  casting every op to fp32 at runtime — a single NER inference took ~1150 ms on
  CPU (onnxruntime 1.29).
  - **NER model (Layer 3, RoBERTa)** — **CPU → `model_int8.onnx`**: **~23 ms**
    (~50x faster than fp16 on CPU), download ~340 MB (was 677 MB). Accuracy is
    unchanged: 99.88% token agreement with fp16 and **0.02%** accuracy delta on
    the CoNLL-2003 test set. **GPU → `model_fp16.onnx`** (fp16 tensor cores).
  - **PII model (Layer 4, DeBERTa)** — stays **fp32 on CPU** (~37 ms). int8 was
    evaluated and rejected: DeBERTa's disentangled attention degrades badly under
    dynamic int8 (entity-token agreement dropped to ~36%). **GPU → fp16** when a
    fp16 file is present.
  - Missing weight files fall back gracefully (int8 → fp32 → fp16), so existing
    model repos keep working.

## [2.2.6]

### Fixed
- **Transformer / PII model layers failing to load on modern PyTorch.** The
  optional `transformers` extra pulled `optimum` 1.x, whose ONNX code imports a
  private symbol (`torch.onnx.symbolic_opset14._attention_scale`) that was
  removed in newer torch releases, causing Layers 3 & 4 to silently fall back to
  regex-only. The extras now require `optimum>=2.0` + `optimum-onnx`, which are
  compatible with current torch. No API changes.

## [2.2.5]

- Sequential layered detection (regex → Presidio → NER transformer → PII model)
  with smart escalation.
- India + North America PII patterns, API secrets, cloud-provider keys.
- Zero-dependency regex layer; optional `presidio`, `transformers`, `gpu`, `full` extras.
