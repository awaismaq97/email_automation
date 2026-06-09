
An assignment project that benchmarks two different LLM-based pipelines for extracting structured data from email receipt images. The goal is to classify each receipt into one of four known templates and populate a strict JSON schema with the extracted values.

---

## Problem Statement

Given 50 email receipt screenshots from four different merchants, the task is to:

1. Identify which merchant template each receipt belongs to.
2. Extract all relevant fields and output a clean, validated JSON object matching the corresponding schema exactly.

---

## Dataset

The `dataset/` folder contains **50 PNG images** of email receipts from four merchants:

| Template Name | Merchant |
|---|---|
| `stripe_udemyx_receipt` | UdemyX (Stripe-powered invoices) |
| `google_play_subscription` | Google Play subscription confirmations |
| `shophive_order_confirmation` | Shophive e-commerce order confirmations |
| `meta_instagram_receipt` | Meta / Instagram ad billing receipts |

The dataset is evenly distributed across all four templates (roughly 10 images each, cycling in a predictable pattern).

---

## Schemas

Each template has a strict schema with specific field names, types, and formats. Key details:

**`stripe_udemyx_receipt`**
```json
{
  "merchant": "UdemyX",
  "receipt_number": "####-####",
  "amount_paid_usd": 0.00,
  "date_paid": "Mon DD, YYYY",
  "payment_last4": "####",
  "line_items": [{"description": "string", "period": "YYYY-MM-DD-YYYY-MM-DD", "amount_usd": 0.00}]
}
```

**`google_play_subscription`**
```json
{
  "merchant": "Google Play",
  "order_number": "SOP.XXXX-XXXX-XXXX-XXXXX",
  "order_date": "Mon DD, YYYY HH:MM:SS AM/PM GMT+5",
  "account_email": "name@domain",
  "item": "string",
  "price_monthly_rs": 0.00,
  "price_yearly_rs": 0.00,
  "payment_method": "Brand-####",
  "auto_renew": true,
  "tax_rs": 0.00,
  "total_rs": 0.00
}
```

**`shophive_order_confirmation`**
```json
{
  "merchant": "Shophive",
  "order_id": "string",
  "placed_at": "Mon DD, YYYY, HH:MM:SS AM/PM",
  "customer_name": "string",
  "billing_address": "line1 city, postcode; Pakistan",
  "shipping_address": "line1; city, postcode; Pakistan",
  "phone": "03XXXXXXXXX",
  "payment_method": "Cash On Delivery",
  "cod_fee_rs": 0.00,
  "items": [{"name": "string", "sku": "string", "qty": 0, "unit_price_rs": 0.00, "line_total_rs": 0.00}],
  "shipping_rs": 0.00,
  "subtotal_rs": 0.00,
  "grand_total_rs": 0.00
}
```

**`meta_instagram_receipt`**
```json
{
  "merchant": "Meta Ads",
  "amount_billed_pkr": 0.00,
  "date_range": "D Mon YYYY, HH:MM - D Mon YYYY, HH:MM",
  "product_type": "Meta ads",
  "payment_method": "Brand-####",
  "reference": "XXXXXXXXXX",
  "campaigns": [{"title": "string", "amount_pkr": 0.00, "result": "Results: N,NNN Impressions"}],
  "total_pkr": 0.00
}
```

---

## Two Pipelines

### Pipeline 1 — Direct Vision (Gemini 2.5 Flash)

`code.ipynb` → Cell 1

Images are sent **directly to Gemini 2.5 Flash** as multimodal input. The model receives the image along with all four schemas and a detailed prompt, and responds with a JSON object containing the identified template and extracted data.

**Flow:**
```
Receipt Image → Gemini 2.5 Flash (vision + prompt) → JSON extraction → Validation → JSONL output
```

**Output:** `predictions (gemini-flash-2.5).jsonl`

---

### Pipeline 2 — Two-Stage (LlamaParse + Gemini Flash)

`code.ipynb` → Cell 3

A two-stage pipeline where:
1. **LlamaParse** converts the receipt image into structured Markdown text (OCR + layout understanding).
2. **Gemini Flash** then receives the Markdown text (not the image) along with the schemas and extracts the structured JSON.

**Flow:**
```
Receipt Image → LlamaParse (OCR → Markdown) → Gemini Flash (text + prompt) → JSON extraction → Validation → JSONL output
```

**Output:** `predictions (Llama Parser).jsonl`

---

## Validation

Both pipelines run the same validation step after each extraction:

- Checks that the response contains both `"template"` and `"pred"` keys.
- Verifies the template name is one of the four known schemas.
- Confirms all required keys from the schema are present in `"pred"`.
- Does a type check on each field (with int/float flexibility).

Any record that fails validation is logged with an error message and skipped from the output.

---

## Prompt Engineering (`prompt_evolution.md`)

Both pipelines went through two rounds of prompt refinement.

### Gemini Direct Vision Prompts

**V1 → V2 fix:** Two issues were observed:
- `google_play_subscription`: `payment_method` values had extra spaces (e.g., `"Visa - 6942"` instead of `"Visa-6942"`).
- `stripe_udemyx_receipt`: `receipt_number` had an extra leading `#` character.

The V2 prompt added explicit constraints for both: *"no space in payment_method"* and *"receipt number is just number and hyphen."* No further issues were observed after V2.

### LlamaParse + Gemini Prompts

**V1 → V2 fix:** One issue was observed:
- `stripe_udemyx_receipt`: The `period` field inside `line_items` contained a Unicode em-dash artifact (`\u2014`) embedded in the date string (e.g., `"2022-01-11\u20142022-01-31"`), introduced by LlamaParse's Markdown rendering.

The V2 prompt added the instruction: *"If you are encountering some strange value in provided markdown, you are supposed to match that to provided schema."* No further issues were observed after V2.

---

## Output Format

Both pipelines produce a `.jsonl` file where each line is a JSON object:

```json
{
  "id": 1,
  "template": "stripe_udemyx_receipt",
  "pred": {
    "merchant": "UdemyX",
    "receipt_number": "1321-8364",
    "amount_paid_usd": 312.35,
    ...
  }
}
```

---

## Pipeline Comparison

| Aspect | Gemini Direct Vision | LlamaParse + Gemini |
|---|---|---|
| Input to LLM | Raw image (multimodal) | Parsed Markdown text |
| OCR handling | Built into Gemini | Handled by LlamaParse |
| String accuracy | Higher (reads image directly) | Occasionally introduces OCR artifacts |
| Cost | Single API call per image | Two API calls per image |
| Robustness | Single point of failure | More resilient; OCR and extraction are decoupled |
| Notable issue | Minor formatting quirks fixed via prompt | Unicode em-dash artifacts in date periods |

---

## Setup & Usage

### Prerequisites

```bash
pip install google-generativeai pillow llama-cloud-services nest_asyncio
```

### Environment Variables

```bash
set GEMINI_API_KEY=your_gemini_api_key_here
set LLAMA_CLOUD_API_KEY=your_llama_cloud_api_key_here
```

### Running

Open `code.ipynb` in Jupyter and run the cells:

- **Cell 1** — runs the Gemini direct vision pipeline, outputs `output/predictions.jsonl`
- **Cell 2** — installs `nest_asyncio` (required for LlamaParse async calls in Jupyter)
- **Cell 3** — runs the LlamaParse + Gemini two-stage pipeline

The `dataset/` folder must contain the receipt images before running.

---

## Repository Structure

```
Awais_MSDS24035_01/
├── code.ipynb                          # Main notebook with both pipelines
├── dataset/                            # 50 receipt image PNGs
│   ├── email_receipt (1).png
│   ├── email_receipt (2).png
│   └── ... (50 total)
├── predictions (gemini-flash-2.5).jsonl  # Output from Pipeline 1
├── predictions (Llama Parser).jsonl      # Output from Pipeline 2
└── prompt_evolution.md                 # Prompt iteration history and reasoning
```

---

## Author

**Awais** — MSDS24035
