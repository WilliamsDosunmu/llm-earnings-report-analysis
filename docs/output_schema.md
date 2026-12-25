# Structured output schema (planned)

Each extracted item should contain:
- `document_id`: stable source identifier
- `company`: issuer name or identifier
- `reporting_period`: fiscal period
- `category`: metric, guidance, risk, outlook or commentary
- `field_name`: normalised field
- `value`: extracted value, if applicable
- `unit`: currency, percentage, shares or other unit
- `direction`: increase, decrease, unchanged or not applicable
- `evidence_text`: supporting source span
- `page_or_section`: source location
- `review_status`: unreviewed, accepted, corrected or rejected

Missing values must remain explicit; do not invent values or evidence.
