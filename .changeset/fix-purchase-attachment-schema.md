---
"fiken-mcp": patch
---

Fix `fiken_add_purchase_attachment` advertising an empty input schema, which made clients send its arguments as strings and fail validation.
