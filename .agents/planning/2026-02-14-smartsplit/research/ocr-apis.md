# OCR API Research for SmartSplit — Receipt Scanning

**Date:** 2026-02-14
**Purpose:** Evaluate free/low-cost OCR APIs for extracting structured data from receipts (line items, totals, tax, tip).

> **Note:** Pricing figures are based on published rates as of early 2025. Verify current pricing before committing — cloud providers adjust tiers periodically.

---

## 1. Google Cloud Vision API

| Attribute | Details |
|---|---|
| **Free tier** | 1,000 units/month (TEXT_DETECTION or DOCUMENT_TEXT_DETECTION) |
| **Paid pricing** | $1.50 per 1,000 units (1–5M), $0.60 per 1,000 units (5M+) |
| **Receipt features** | Raw OCR only — no structured receipt parsing. Returns full text; you must parse line items, totals, tax yourself. |
| **Accuracy** | Excellent raw text recognition. Handles varied fonts, low contrast, and skewed images well. |
| **Python integration** | `google-cloud-vision` SDK. Straightforward; ~10 lines to call. Well-documented. |

**Strengths:** High accuracy, generous free tier for prototyping, excellent multi-language support.
**Weaknesses:** No receipt-specific extraction — you need custom post-processing or an LLM to structure the output.

---

## 2. AWS Textract

| Attribute | Details |
|---|---|
| **Free tier** | 1,000 pages/month for Detect Text, 100 pages/month for AnalyzeExpense — free for first 3 months only (not perpetual). |
| **Paid pricing** | DetectText: $1.50/1,000 pages. AnalyzeExpense: $10.00/1,000 pages ($0.01/receipt). |
| **Receipt features** | **AnalyzeExpense** is purpose-built for receipts. Extracts vendor name, date, line items (description, quantity, price), subtotal, tax, tip, total. Returns structured JSON. |
| **Accuracy** | Very high for receipts. AnalyzeExpense is trained on receipt layouts and handles common formats reliably. |
| **Python integration** | `boto3` SDK. Requires AWS account + IAM setup. Slightly more boilerplate than GCP. |

**Strengths:** AnalyzeExpense is the best receipt-specific offering from a major cloud provider — structured output with no custom parsing needed.
**Weaknesses:** Free tier expires after 3 months. At $0.01/receipt it is affordable but not free. IAM/AWS setup overhead.

---

## 3. Azure Document Intelligence (formerly Form Recognizer)

| Attribute | Details |
|---|---|
| **Free tier** | 500 pages/month (perpetual free tier on F0 SKU). |
| **Paid pricing** | Prebuilt receipt model: $10.00/1,000 pages on S0 tier. Read model (raw OCR): $1.50/1,000 pages. |
| **Receipt features** | **Prebuilt Receipt model** extracts merchant name, address, phone, date/time, line items (name, quantity, price), subtotal, tax, tip, total. Structured JSON output. |
| **Accuracy** | Very high. The prebuilt receipt model handles US receipts well; international receipts may need the custom model. |
| **Python integration** | `azure-ai-formrecognizer` SDK. Clean async-friendly API. Good docs. |

**Strengths:** Perpetual free tier (500/month) is the best among major clouds for ongoing free usage. Receipt model output is well-structured.
**Weaknesses:** 500 pages/month may be tight for production. S0 pricing same ballpark as Textract.

---

## 4. OCR.space

| Attribute | Details |
|---|---|
| **Free tier** | 25,000 requests/month (rate limited to ~500/day). Max file size 1 MB (free), 5 MB (paid). |
| **Paid pricing** | PRO plan starts ~$20/month for higher limits, larger files, faster processing. |
| **Receipt features** | Raw OCR only — returns text blocks. No structured receipt extraction. Two OCR engines available (Engine 1 general, Engine 2 better for receipts). |
| **Accuracy** | Moderate. Engine 2 is reasonable for clean, printed receipts. Struggles with low-quality images, thermal fading, and complex layouts. |
| **Python integration** | Simple REST API with `requests`. No SDK needed. Very easy to integrate. |

**Strengths:** Very generous free tier (25K/month). Simple API, no cloud account needed — just an API key.
**Weaknesses:** Lower accuracy than cloud giants. No structured receipt parsing. File size limit on free tier is restrictive for high-res photos.

---

## 5. Mindee

| Attribute | Details |
|---|---|
| **Free tier** | 250 pages/month (perpetual). |
| **Paid pricing** | Starter ~$0.05/page after free tier. Volume discounts available. |
| **Receipt features** | **Expense Receipt API** is purpose-built. Extracts date, time, merchant, line items (description, quantity, unit price, total price), subtotal, taxes, tip, total, currency, payment method. |
| **Accuracy** | High for receipts. Purpose-trained models. Handles US and international formats. |
| **Python integration** | `mindee` Python SDK. Very clean, modern API. Excellent developer experience. FastAPI-friendly. |

**Strengths:** Best developer experience of any receipt-specific API. Output is immediately usable — no post-processing. Free tier is perpetual.
**Weaknesses:** 250 free pages is limited. Paid pricing ($0.05/page) is 5x more expensive than Textract per receipt.

---

## 6. Veryfi

| Attribute | Details |
|---|---|
| **Free tier** | 50–100 documents/month on free plan (varies; check current offering). |
| **Paid pricing** | Starts ~$0.08–$0.12/document. Plans from ~$30/month. |
| **Receipt features** | Full receipt and invoice extraction: vendor, date, line items, categories, tax, tip, total, payment type. Also auto-categorizes expenses. |
| **Accuracy** | Very high. Specializes in financial document extraction. Real-time processing. |
| **Python integration** | `veryfi` Python SDK. Simple and well-documented. |

**Strengths:** Highest specialization — built exclusively for receipts/invoices. Auto-categorization is a bonus for expense splitting.
**Weaknesses:** Most expensive option. Small free tier. Overkill if you only need basic field extraction.

---

## 7. Tesseract (Open Source)

| Attribute | Details |
|---|---|
| **Free tier** | Unlimited — fully open source (Apache 2.0). |
| **Paid pricing** | $0 (self-hosted). |
| **Receipt features** | Raw OCR only. No structured extraction. Requires significant pre-processing (binarization, deskew, noise removal) for receipts. |
| **Accuracy** | Low-to-moderate on receipts without heavy pre-processing. Poor on thermal/faded receipts. Good on clean, high-contrast documents. |
| **Python integration** | `pytesseract` wrapper. Easy to install (`apt install tesseract-ocr`). |

**Strengths:** Free forever. No API limits. Full control. Good fallback option.
**Weaknesses:** Accuracy gap vs. cloud APIs is significant for receipts. Requires image pre-processing pipeline. No structured output — must build your own parser.

---

## Comparison Table

| API | Free Tier | Cost/Receipt (Paid) | Receipt Parsing | Accuracy | Integration Effort |
|---|---|---|---|---|---|
| **Google Cloud Vision** | 1,000/mo (perpetual) | ~$0.0015 | None (raw OCR) | High | Low |
| **AWS Textract** | 100/mo (3 months only) | $0.01 | Full (AnalyzeExpense) | Very High | Medium |
| **Azure Doc Intelligence** | 500/mo (perpetual) | $0.01 | Full (Receipt model) | Very High | Low |
| **OCR.space** | 25,000/mo (perpetual) | ~$0.001 | None (raw OCR) | Moderate | Very Low |
| **Mindee** | 250/mo (perpetual) | $0.05 | Full (Receipt API) | High | Very Low |
| **Veryfi** | ~50–100/mo | $0.08–0.12 | Full + categories | Very High | Low |
| **Tesseract** | Unlimited | $0 | None (raw OCR) | Low-Moderate | Medium (setup) |

---

## Recommendation for SmartSplit

### Primary: Azure Document Intelligence (Free Tier) + Mindee (Fallback)

**Rationale:**

1. **Azure Document Intelligence** is the top choice because:
   - Perpetual free tier of 500 receipts/month is sufficient for an early-stage app.
   - The prebuilt receipt model returns structured JSON with line items, tax, tip, and totals — exactly what SmartSplit needs for bill splitting.
   - No custom parsing logic required. Directly map API output to your data model.
   - At $0.01/receipt beyond the free tier, scaling cost is manageable.

2. **Mindee** as a secondary/fallback option because:
   - Best developer experience and Python SDK.
   - 250 free receipts/month supplements Azure if you hit limits.
   - Receipt-specific extraction quality is excellent.

3. **Tesseract** as an offline/emergency fallback:
   - Use for users who want offline processing or when API budgets are exhausted.
   - Pair with an LLM (e.g., a local model or GPT) to structure the raw OCR text into receipt fields. This "Tesseract + LLM" combo can be surprisingly effective.

### Architecture Suggestion

```
Receipt Image
    |
    v
[Azure Doc Intelligence - Prebuilt Receipt Model]
    |
    +--> Success: structured JSON --> SmartSplit data model
    |
    +--> Failure/Limit hit: fallback to Mindee Receipt API
    |
    +--> Offline/Budget exhausted: Tesseract + LLM structuring
```

### Cost Projection

| Monthly Receipts | Cost (Azure Free + Paid) | Cost (Mindee Free + Paid) |
|---|---|---|
| 500 | $0 | $12.50 |
| 1,000 | $5.00 | $37.50 |
| 5,000 | $45.00 | $237.50 |

For SmartSplit's early stage (likely under 500 receipts/month), **the Azure free tier alone covers the workload at zero cost** while providing production-grade structured receipt extraction.

### Why Not the Others?

- **Google Cloud Vision:** Great OCR but no receipt parsing — you'd need to build or prompt-engineer a parser, adding complexity and reducing reliability.
- **AWS Textract AnalyzeExpense:** Excellent feature set, but the free tier expires after 3 months. Azure's perpetual free tier is more sustainable for a bootstrapped project.
- **OCR.space:** Generous free tier but accuracy and lack of structured output make it unsuitable as a primary option.
- **Veryfi:** Best quality but too expensive for a cost-conscious project.
