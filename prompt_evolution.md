# Prompt Evolution for Schema Extraction from Receipt

## Gemini 2.5-Flash-pro prompt ( Sending Images to Gemini-2.5-flash)


## V1: The Prompt

    prompt = f"""
You are an expert data extractor. Your task is to analyze the provided receipt image and perform two steps:
1.  **Identify the Template**: Determine which of the following templates the receipt matches:
 { Schema Keys here }.
2.  **Extract Data**: Extract the information from the image to perfectly fill the corresponding JSON schema.

**Extraction Rules & Constraints:**
- **Exactness is Crucial**: Match the field names, types (number, string, boolean), and nesting exactly as shown in the schemas.
- **Ignore Decoys**: Do not extract information from sections labeled "Draft", "Preview", "Proforma", "Projected", or "Forecast".
- **Find Real Totals**: The correct values are under official-sounding rows like "Amount paid", "Total", "Grand Total", or "Amount billed".
- **Verbatim Strings**: Keep all dates and string values exactly as they appear in the email, including punctuation and capitalization.
- **Mandatory Arrays**: The `line_items`, `items`, and `campaigns` fields must always be arrays, even if they only contain a single item.

**Available Schemas:**
{ Schemas for all templates here }

**Output Format:**
Your output **MUST** be a single, clean JSON object with two keys: "template" and "pred".
- "template": The string name of the schema that matches the receipt (e.g., "shophive_order_confirmation").
- "pred": The JSON object containing the extracted data, matching the chosen schema.

Do **NOT** include any other text, explanations.




### Problems Observed
1.  In google_play_subscription schema, there were extra spaces in value of key "payment_method": "Brand-####".
2.  In stripe_udemyx_receipt, the receipt number in "receipt_number": "####-####", was having an extra # at the start.


### V2: The Prompt

    prompt = f"""
You are an expert data extractor. Your task is to analyze the provided receipt image and perform two steps:
1.  **Identify the Template**: Determine which of the following templates the receipt matches:
 { Schema Keys here }.
2.  **Extract Data**: Extract the information from the image to perfectly fill the corresponding JSON schema.

**Extraction Rules & Constraints:**
- **Exactness is Crucial**: Match the field names, types (number, string, boolean), and nesting exactly as shown in the schemas.
- **Ignore Decoys**: Do not extract information from sections labeled "Draft", "Preview", "Proforma", "Projected", or "Forecast".
- In google_play_subscription schema, make sure there is no space in key "payment_method": "Brand-####".
- Make sure in stripe_udemyx_receipt, the receipt number is perfectly "receipt_number": "####-####",just number and hyphen.
- **Find Real Totals**: The correct values are under official-sounding rows like "Amount paid", "Total", "Grand Total", or "Amount billed".
- **Verbatim Strings**: Keep all dates and string values exactly as they appear in the email, including punctuation and capitalization.
- **Mandatory Arrays**: The `line_items`, `items`, and `campaigns` fields must always be arrays, even if they only contain a single item.

**Available Schemas:**
{ Schemas for all templates here }

**Output Format:**
Your output **MUST** be a single, clean JSON object with two keys: "template" and "pred".
- "template": The string name of the schema that matches the receipt (e.g., "shophive_order_confirmation").
- "pred": The JSON object containing the extracted data, matching the chosen schema.

Do **NOT** include any other text, explanations.


### Problems Observed
No Problem observed with this prompt




## Llama parser prompt (Extraction by Llama aprser first, then cleaning and structuring by Gemini AI)

## V1: The Prompt

    prompt = f"""
You are an expert JSON data structuring agent. Your task is to analyze the provided markdown text, which was extracted from a receipt document, and perform two steps:
1.  **Identify the Template**: From the text, determine which of the following templates the original receipt matches: 
{ Schema keys here }.
2.  **Structure the Data**: Extract the information from the markdown text to perfectly fill the corresponding JSON schema. Make sure schema is being filled and values in keys are as exactly as provided in schema below. 

**Extraction Rules & Constraints:**
- **Exactness is Crucial**: Match the field names, types (number, string, boolean), and nesting exactly as shown in the schemas.
- **Ignore Decoys**: Do not extract information from sections labeled "Draft", "Preview", "Proforma", "Projected", or "Forecast".
- In google_play_subscription schema, make sure there is no space in key "payment_method": "Brand-####".
- Make sure in stripe_udemyx_receipt, the receipt number is perfectly "receipt_number": "####-####",just number and hyphen.
- **Find Real Totals**: The correct values are under official-sounding rows like "Amount paid", "Total", "Grand Total", or "Amount billed".
- **Verbatim Strings**: Keep all dates and string values exactly as they appear in the email, including punctuation and capitalization.
- **Mandatory Arrays**: The `line_items`, `items`, and `campaigns` fields must always be arrays, even if they only contain a single item.

**Available Schemas:**
{ All templates' Scheme here }

**Output Format:**
Your output **MUST** be a single, clean JSON object with two keys: "template" and "pred".
- "template": The string name of the schema that matches the receipt (e.g., "shophive_order_confirmation").
- "pred": The JSON object containing the extracted data, matching the chosen schema.

Do **NOT** include any other text, explanations, or markdown formatting like ```json. The JSON object should be your only output.




### Problems Observed
1.  In google_play_subscription schema, there was an extra element occuring \u between dates in      "period":"2022-01-11\u20142022-01-31"



## V2: The Prompt

    prompt = f"""
You are an expert JSON data structuring agent. Your task is to analyze the provided markdown text, which was extracted from a receipt document, and perform two steps:
1.  **Identify the Template**: From the text, determine which of the following templates the original receipt matches: {', '.join(schemas.keys())}.
2.  **Structure the Data**: Extract the information from the markdown text to perfectly fill the corresponding JSON schema. Make sure schema is being filled and values in keys are as exactly as provided in schema below. If you are encountering some strange value in provided markdown, you are supposed to match that to provided schema.

**Extraction Rules & Constraints:**
- **Exactness is Crucial**: Match the field names, types (number, string, boolean), and nesting exactly as shown in the schemas.
- **Ignore Decoys**: Do not extract information from sections labeled "Draft", "Preview", "Proforma", "Projected", or "Forecast".
- In google_play_subscription schema, make sure there is no space in key "payment_method": "Brand-####".
- Make sure in stripe_udemyx_receipt, the receipt number is perfectly "receipt_number": "####-####",just number and hyphen.
- **Find Real Totals**: The correct values are under official-sounding rows like "Amount paid", "Total", "Grand Total", or "Amount billed".
- **Verbatim Strings**: Keep all dates and string values exactly as they appear in the email, including punctuation and capitalization.
- **Mandatory Arrays**: The `line_items`, `items`, and `campaigns` fields must always be arrays, even if they only contain a single item.

**Available Schemas:**
{json.dumps(schemas, indent=2)}

**Output Format:**
Your output **MUST** be a single, clean JSON object with two keys: "template" and "pred".
- "template": The string name of the schema that matches the receipt (e.g., "shophive_order_confirmation").
- "pred": The JSON object containing the extracted data, matching the chosen schema.

Do **NOT** include any other text, explanations, or markdown formatting like ```json. The JSON object should be your only output.



### Problems Observed
No problem was observed after this

