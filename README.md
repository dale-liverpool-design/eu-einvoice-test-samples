# EU e-invoice test samples

A collection of European electronic invoices for testing parsers, validators and converters. It contains five XML invoices and one hybrid PDF covering **EN 16931**, **XRechnung 3.0.2** (UBL and CII), **Peppol BIS Billing 3.0**, **ZUGFeRD 2.3** and **Factur-X**.

> **Test data only.** All invoices use purely fictitious company data. The XML invoices, including the XML embedded in the hybrid PDF, pass official EN 16931 validation and, where applicable, the official XRechnung or Peppol validation rules for their own profile. Do not submit these files as real invoices or make payments based on them.

Maintained by [XML Invoice Converter](https://xmlinvoiceconverter.com/). The same files are available from the [online sample library](https://xmlinvoiceconverter.com/samples/).

## Samples

| Standard | Version and profile | Syntax | File | SHA-256 | Key features |
|---|---|---|---|---|---|
| XRechnung | 3.0.2 — XRechnung 3.0.2 (EN 16931 CIUS) | UBL 2.1 | [`samples/sample-xrechnung-3.0.2-ubl.xml`](samples/sample-xrechnung-3.0.2-ubl.xml) | `06ab2e166bc132585e19248eef44b0a22fb2a220a2bc337b533883a9d36af2ae` | Leitweg-ID `04011000-1234512345-06` in BT-10, seller contact, email endpoints, SEPA credit transfer, German VAT at 19% and 7% MwSt |
| XRechnung | 3.0.2 — XRechnung 3.0.2 (EN 16931 CIUS) | UN/CEFACT CII D16B | [`samples/sample-xrechnung-3.0.2-cii.xml`](samples/sample-xrechnung-3.0.2-cii.xml) | `349f38e8aafb27ff6d293660c60e9c1cd17d41b88c0bdecdce0ff2c153bb8499` | Same German invoice as the XRechnung UBL sample, encoded as CII; Leitweg-ID and mixed 19% / 7% MwSt |
| Peppol BIS Billing | 3.0 — Peppol BIS Billing 3.0 | UBL 2.1 | [`samples/sample-peppol-bis-3.0-ubl.xml`](samples/sample-peppol-bis-3.0-ubl.xml) | `1bd99796ddb71420378a61c0835ed20b7ee170b3a892f8c8477405de344b7024` | Cross-border invoice from the Netherlands to Belgium; seller EAS `0088` (GLN), buyer EAS `0208` (Belgian enterprise number); reverse-charge VAT category `AE` |
| ZUGFeRD | 2.3 — EN 16931 (COMFORT) | UN/CEFACT CII D16B | [`samples/sample-zugferd-2.3-en16931-cii.xml`](samples/sample-zugferd-2.3-en16931-cii.xml) | `e009f1118a7cf7d0889aa8186d564c8cd4cb1e9a970401bf6e872eef362e7d77` | Standalone German CII invoice with a single VAT breakdown at 19% MwSt and SEPA credit transfer |
| Factur-X | 1.0 — EN 16931 | UN/CEFACT CII D16B | [`samples/sample-factur-x-en16931-cii.xml`](samples/sample-factur-x-en16931-cii.xml) | `55fd50045cfb7fa4589632be6aa62957bdfb163e02469f45cac0b0369d231a01` | French domestic invoice; seller and buyer SIREN identifiers (scheme `0002`), French VAT IDs, 20% TVA, accented UTF-8 text |
| ZUGFeRD / Factur-X | 2.3 — EN 16931 | PDF/A-3 + CII D16B | [`samples/sample-zugferd-2.3-hybrid.pdf`](samples/sample-zugferd-2.3-hybrid.pdf) | `ed23d7ecaf8d2f980f14c08f2cb45a3dc367d3fecc9665300c00dc71cf7afee8` | Readable PDF with the French EN 16931 CII invoice embedded as `factur-x.xml`; SIREN identifiers and 20% TVA |

Byte sizes, specification identifiers and descriptions in English, German and French are recorded in [`samples-manifest.json`](samples-manifest.json).

### Expected totals

All amounts are in EUR.

| File | Net | VAT | Gross / payable |
|---|---:|---:|---:|
| [`sample-xrechnung-3.0.2-ubl.xml`](samples/sample-xrechnung-3.0.2-ubl.xml) | 1060.00 | 194.20 | 1254.20 |
| [`sample-xrechnung-3.0.2-cii.xml`](samples/sample-xrechnung-3.0.2-cii.xml) | 1060.00 | 194.20 | 1254.20 |
| [`sample-peppol-bis-3.0-ubl.xml`](samples/sample-peppol-bis-3.0-ubl.xml) | 1690.00 | 0.00 | 1690.00 |
| [`sample-zugferd-2.3-en16931-cii.xml`](samples/sample-zugferd-2.3-en16931-cii.xml) | 1000.00 | 190.00 | 1190.00 |
| [`sample-factur-x-en16931-cii.xml`](samples/sample-factur-x-en16931-cii.xml) | 1000.00 | 200.00 | 1200.00 |
| [`sample-zugferd-2.3-hybrid.pdf`](samples/sample-zugferd-2.3-hybrid.pdf) | 1000.00 | 200.00 | 1200.00 |

### Notes on individual files

- **XRechnung:** The two XRechnung files describe the same invoice. Use them to compare UBL and CII parsing or to test conversion between the two syntaxes.
- **Peppol:** The Dutch seller uses electronic address scheme `0088` and the Belgian buyer uses `0208`. See the [Peppol EAS endpoint ID guide](https://xmlinvoiceconverter.com/guides/peppol-eas-endpoint-ids/) for these and other schemes.
- **Factur-X:** The French files identify both parties by SIREN. They do not contain a 14-digit SIRET.
- **Hybrid PDF:** The PDF is built in the style of PDF/A-3b and contains an embedded `factur-x.xml` attachment. The embedded XML has been validated; the PDF itself has not been certified with a PDF/A checker such as veraPDF. The embedded XML represents the same French transaction as the standalone Factur-X XML file but is not byte-identical to it.
- **Profiles:** Validate each file against its own profile. A generic EN 16931 invoice is not necessarily a valid XRechnung, and an XRechnung does not necessarily satisfy every Peppol rule.

## Quick start

### Check file integrity and XML syntax

Run from the root of this repository with Python 3:

```bash
python3 - <<'PY'
import hashlib, json
import xml.etree.ElementTree as ET

with open("samples-manifest.json", encoding="utf-8") as f:
    manifest = json.load(f)

for sample in manifest["samples"]:
    with open(sample["path"], "rb") as f:
        data = f.read()
    assert len(data) == sample["byte_size"], sample["path"]
    assert hashlib.sha256(data).hexdigest() == sample["sha256"], sample["path"]
    if sample["path"].endswith(".xml"):
        ET.fromstring(data)
    print("OK", sample["path"])
PY
```

### Validate from the command line with curl

Requires Bash, curl and jq. Validate one XML invoice:

```bash
jq -Rs '{xml: .}' samples/sample-xrechnung-3.0.2-ubl.xml |
  curl -sS --fail-with-body https://xmlinvoiceconverter.com/api/validate/ \
    -H 'Content-Type: application/json' \
    --data-binary @- |
  jq '{valid, errors, warnings}'
```

Validate every XML file:

```bash
for file in samples/*.xml; do
  echo "== $file"
  jq -Rs '{xml: .}' "$file" |
    curl -sS --fail-with-body https://xmlinvoiceconverter.com/api/validate/ \
      -H 'Content-Type: application/json' \
      --data-binary @- |
    jq -e 'if .valid then {valid, detectedFormat} else error(tojson) end' || exit 1
done
```

Validate the hybrid PDF (Linux, GNU coreutils):

```bash
jq -n --arg pdf "$(base64 -w 0 samples/sample-zugferd-2.3-hybrid.pdf)" '{pdfBase64: $pdf}' |
  curl -sS --fail-with-body https://xmlinvoiceconverter.com/api/validate/ \
    -H 'Content-Type: application/json' \
    --data-binary @- |
  jq '{valid, embeddedFilename, errors}'
```

Extract the embedded XML locally with Poppler:

```bash
pdfdetach -save 1 -o /tmp/factur-x.xml samples/sample-zugferd-2.3-hybrid.pdf
```

### Convert between formats

```bash
jq -Rs '{xml: ., format: "zugferd"}' samples/sample-xrechnung-3.0.2-ubl.xml |
  curl -sS --fail-with-body https://xmlinvoiceconverter.com/api/convert/ \
    -H 'Content-Type: application/json' \
    --data-binary @- |
  jq -r '.xml' > /tmp/converted.xml
```

Supported `format` values are `xrechnung`, `peppol`, `zugferd` and `factur-x`. Conversions count against the service's conversion allowance. Check the converted document before using it. See the [API documentation](https://xmlinvoiceconverter.com/api-docs/) for the full request and response contract.

### Validate online

Open the [XRechnung validator](https://xmlinvoiceconverter.com/xrechnung-validator/) or the [EN 16931 validator](https://xmlinvoiceconverter.com/en16931-validator/) and upload a file. These links load a sample and validate it directly:

- [XRechnung 3.0.2 sample (UBL 2.1)](https://xmlinvoiceconverter.com/xrechnung-validator/?sample=xrechnung-3.0.2-ubl)
- [XRechnung 3.0.2 sample (UN/CEFACT CII D16B)](https://xmlinvoiceconverter.com/xrechnung-validator/?sample=xrechnung-3.0.2-cii)
- [Peppol BIS Billing 3.0 sample (UBL 2.1)](https://xmlinvoiceconverter.com/xrechnung-validator/?sample=peppol-bis-3.0-ubl)
- [ZUGFeRD 2.3 sample (EN 16931 CII)](https://xmlinvoiceconverter.com/xrechnung-validator/?sample=zugferd-2.3-en16931-cii)
- [Factur-X sample (EN 16931 CII)](https://xmlinvoiceconverter.com/xrechnung-validator/?sample=factur-x-en16931-cii)
- [ZUGFeRD 2.3 / Factur-X hybrid PDF sample](https://xmlinvoiceconverter.com/xrechnung-validator/?sample=zugferd-2.3-hybrid)

To create or convert an invoice in the browser, use the [XML Invoice Converter homepage](https://xmlinvoiceconverter.com/).

## Using the samples in your tests

- Parse every XML file and compare the resulting totals with the table above.
- Check that your UBL and CII readers return equivalent values for the two XRechnung files.
- Extract the PDF attachment and confirm that its filename is `factur-x.xml`.
- Preserve UTF-8 characters such as those in the French company names.
- Create negative tests by copying a file and removing or changing one field, for example the Leitweg-ID in `cbc:BuyerReference` or one of the document totals. Keep the original files unchanged so their checksums remain valid.

## Reference guides

- [Leitweg-ID format and checker](https://xmlinvoiceconverter.com/guides/xrechnung-leitweg-id-format/) — checks the structure and check digits of a German Leitweg-ID.
- [Peppol EAS endpoint IDs](https://xmlinvoiceconverter.com/guides/peppol-eas-endpoint-ids/) — searchable list of electronic address schemes.
- [XRechnung vs ZUGFeRD](https://xmlinvoiceconverter.com/en/xrechnung-vs-zugferd/) and [ZUGFeRD vs Factur-X](https://xmlinvoiceconverter.com/en/zugferd-vs-factur-x/).
- German: [XRechnung-Validator](https://xmlinvoiceconverter.com/de/xrechnung-validator/). Français : [validateur Factur-X](https://xmlinvoiceconverter.com/fr/validateur-factur-x/).

### Validation error guides

| Rule | Meaning |
|---|---|
| [BR-01](https://xmlinvoiceconverter.com/en/errors/br-01/) | Missing specification identifier (BT-24) |
| [BR-CO-10](https://xmlinvoiceconverter.com/en/errors/br-co-10/) | Sum of invoice line net amounts |
| [BR-CO-13](https://xmlinvoiceconverter.com/en/errors/br-co-13/) | Invoice total without VAT |
| [BR-CO-14](https://xmlinvoiceconverter.com/en/errors/br-co-14/) | Total VAT amount (BT-110) |
| [BR-CO-15](https://xmlinvoiceconverter.com/en/errors/br-co-15/) | Invoice total including VAT |
| [BR-S-08](https://xmlinvoiceconverter.com/en/errors/br-s-08/) | Standard-rated VAT taxable amount |
| [BR-AE-01](https://xmlinvoiceconverter.com/en/errors/br-ae-01/) | Reverse-charge VAT breakdown |
| [BR-IC-11](https://xmlinvoiceconverter.com/en/errors/br-ic-11/) | Delivery date or invoicing period for intra-Community supplies |
| [BR-DE-1](https://xmlinvoiceconverter.com/en/errors/br-de-1/) | Missing XRechnung payment instructions |
| [BR-DE-2](https://xmlinvoiceconverter.com/en/errors/br-de-2/) | Missing XRechnung seller contact (BG-6) |
| [BR-DE-15](https://xmlinvoiceconverter.com/en/errors/br-de-15/) | Missing XRechnung buyer reference (BT-10) |
| [BR-DE-17](https://xmlinvoiceconverter.com/en/errors/br-de-17/) | XRechnung invoice type code (BT-3) |
| [BR-DE-19](https://xmlinvoiceconverter.com/en/errors/br-de-19/) | Invalid XRechnung IBAN |
| [BR-DE-21](https://xmlinvoiceconverter.com/en/errors/br-de-21/) | XRechnung specification identifier |
| [PEPPOL-EN16931-R010](https://xmlinvoiceconverter.com/en/errors/peppol-en16931-r010/) | Missing Peppol buyer electronic address |
| [PEPPOL-EN16931-R020](https://xmlinvoiceconverter.com/en/errors/peppol-en16931-r020/) | Missing Peppol seller electronic address |

### Official specifications and validation artefacts

- [ConnectingEurope/eInvoicing-EN16931](https://github.com/ConnectingEurope/eInvoicing-EN16931) — EN 16931 validation artefacts.
- [itplr-kosit/validator](https://github.com/itplr-kosit/validator) — KoSIT validator used for XRechnung.
- [OpenPeppol/peppol-bis-invoice-3](https://github.com/OpenPeppol/peppol-bis-invoice-3) — Peppol BIS Billing 3.0 artefacts.

## Disclaimer

XML Invoice Converter is an independent conversion and validation tool. It is not a Peppol Access Point, a certified French platform (PDP / plateforme agréée), or a tax or legal adviser, and it is not affiliated with the organisations that maintain these standards. Always verify invoice output before submitting it.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 XML Invoice Converter.
