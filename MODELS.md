# OpenAI model call for MediBudAI

Teaching setup. The app studies an uploaded PDF. It does not prescribe or give a personal care plan.

## Model

Primary model: `gpt-6-luna` (`OPENAI_MODEL`).

`gpt-6-luna` is a reasoning model. Call it with the Responses API, not Chat Completions.

```python
client.responses.create(
    model="gpt-6-luna",
    store=False,
    max_output_tokens=8000,
    reasoning={"effort": "low"},
    instructions=SYSTEM_PROMPT,
    input=[{"role": "user", "content": user_prompt}],
    text={
        "format": {
            "type": "json_schema",
            "name": "medical_document_study",
            "strict": True,
            "schema": ANALYSIS_SCHEMA,
        }
    },
)
```

Why this shape:

- `reasoning.effort` is `low` by default so a class demo stays fast. `none`, `medium`, `high`, `xhigh`, and `max` also work. Do not send `temperature` while reasoning is on.
- `max_output_tokens` includes reasoning tokens. A cap of 3000 can cut the JSON off before it finishes.
- `text.format` is strict `json_schema`, so the reply matches the study-note fields.
- `store=False` keeps the document off OpenAI's stored-response history.
- No tools are passed, so the model cannot browse or run code.
- Read `response.output` for a `refusal` item before trusting `output_text`. An incomplete status means the token cap was hit.

Fallbacks `gpt-4o` and `gpt-4o-mini` use the same Responses call. They are not reasoning models, so they get `temperature=0.2` instead of `reasoning`.

Check the key with `python3 test_scripts/test_openai.py`.
