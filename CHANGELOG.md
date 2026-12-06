# Changelog

All notable changes to `pii-protector` are documented here.

## [2.4.0]

### Added
- **18 new PII types.**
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
