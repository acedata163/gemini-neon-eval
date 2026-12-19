# Evaluate Gemini 4 Neon on evidence-grounded answers

<!-- adc-guide-date=2026-12-19 -->

A long context window can fit a runbook, but it cannot guarantee that an answer cites the right paragraph. This quickstart turns Ace Data Cloud's model-selection advice into two acceptance tests: ask one question with an answer in the document and one that the document cannot answer. Then compare models on **cost per accepted task**, not price per token alone.

## Prerequisites

- Python 3 for the offline example. No packages, API key, or network access are needed.
- For the optional live request: `curl`, `jq`, and an API token for Gemini Chat Completion from the [Ace Data Cloud applications console](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=gemini_neon_eval_readme_api_key). Make sure your account can access `gemini-4-neon`, then load the token into `ACEDATA_API_KEY` without putting it in a file or your shell history. Live requests may incur charges.

## 1. Define a correct answer

Use a fixture with stable paragraph IDs. In this example `R1` permits a rollback after two consecutive failed health checks; `R2` says the on-call engineer records the rollback. A question about the threshold should cite `R1`. A question about audit-log retention should return `not stated` with no citation. Test both: guessing every time and abstaining every time should both fail.

## 2. Run the scoring example offline

Save this as `score.py` and run `python3 score.py`. The rows and costs are synthetic; this tests the scorer, not the model.

```python
from decimal import Decimal

expected = {"rollback": ("2", "R1"), "retention": ("not stated", None)}
# Each row is an attempt: (case, answer, evidence ID, recorded cost in Credits).
attempts = [
    ("rollback", "2", "R2", "0.08"),  # correct answer, wrong evidence
    ("rollback", "2", "R1", "0.07"),  # accepted retry
    ("retention", "not stated", None, "0.05"),
]
accepted = set()
spend = Decimal("0")
for case, answer, evidence, cost in attempts:
    spend += Decimal(cost)
    if (answer.strip().casefold(), evidence) == expected[case]:
        accepted.add(case)
print(f"Accepted {len(accepted)}/{len(expected)} tasks in {len(attempts)} attempts")
print(f"Total: {spend:.2f} Credits")
if accepted:
    print(f"Per accepted task: {spend / len(accepted):.2f} Credits")
else:
    print("Per accepted task: undefined (no accepted tasks)")
```

Expected output:

```text
Accepted 2/2 tasks in 3 attempts
Total: 0.20 Credits
Per accepted task: 0.10 Credits
```

Count the cost of failed attempts, but count each accepted task only once. For less structured questions, have a reviewer verify that the cited passage actually supports the answer.

## 3. Optionally send one live text request

Use the documented Gemini Chat Completion endpoint with a text message and an explicit output budget. The response goes to a file so you can inspect the usage and finish reason. The paid request was not run for this guide.

```bash
: "${ACEDATA_API_KEY:?Set ACEDATA_API_KEY first}"
curl --silent --show-error --fail-with-body --max-time 60 \
  'https://api.acedata.cloud/gemini/chat/completions' \
  -H "Authorization: Bearer ${ACEDATA_API_KEY}" \
  -H 'Content-Type: application/json' \
  --data-binary @- <<'JSON' > response.json
{
  "model": "gemini-4-neon",
  "max_tokens": 4096,
  "messages": [{"role": "user", "content": "Use only this runbook. R1: Roll back after two consecutive failed health checks. R2: The on-call engineer records the rollback. How many consecutive failed health checks trigger a rollback? Reply with a JSON object with answer (string) and evidence (paragraph ID or null). If the answer is absent, use 'not stated' and null."}]
}
JSON
```

If `curl` succeeds, inspect the response:

```bash
jq '{answer: .choices[0].message.content, finish_reason: .choices[0].finish_reason, usage}' response.json
```

The acceptance target is the **semantic content** `{"answer":"2","evidence":"R1"}` inside the returned message, not a guaranteed byte-for-byte response. Asking for JSON in the prompt does not enable schema enforcement. If you need strict machine-readable output, parse and validate the returned text before accepting it. For the abstention case, keep the same runbook and replace the question with “How long are audit logs retained?”

## 4. Compare candidates before choosing a default

- Freeze your prompts, documents, acceptance checks, and retry budget before comparing Neon with another candidate. Record the model ID and settings for each attempt.
- Start small, then add longer fixtures with evidence near the beginning, middle, and end. Keep a set of questions with no answer in the text.
- Compare acceptance rate, time to an accepted answer, and Credits per accepted task. Use billed usage for costs. The vendor USD price scenarios in the launch article are not your account's Credits charges. Thinking can consume billable output even when the final answer is short.
- Escalate to a second model or human review only when it improves acceptance enough to justify the extra latency and spend. Do not assume that a large context window or vendor benchmark will transfer to your workload.

## Common failures

| Symptom | What to check |
| --- | --- |
| HTTP 401 or 403 | Check the token, service permissions, and regional availability before retrying. |
| HTTP 400 or missing model | Check the endpoint, `model` ID, and request fields against the integration guide. Native Gemini options are not automatically available on this endpoint. |
| Empty or truncated answer | Inspect the finish reason and usage. Reasoning can consume part of `max_tokens`; shorten the task or increase the cap within an explicit spend limit. |
| Correct answer, wrong citation | Reject the attempt. A plausible citation is not evidence unless the passage supports the answer. |
| Request times out | Record the attempt and check available usage records before retrying. A client timeout does not establish that the provider stopped processing or billing. |

## Sources

- Ace Data Cloud: [Gemini 4 Neon launch and model-selection analysis](https://platform.acedata.cloud/blog/gemini-4-neon-launch?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=gemini_neon_eval_readme_source_blog)
- Ace Data Cloud: [Gemini Chat Completion API integration guide](https://platform.acedata.cloud/documents/gemini-chat-completion-integration?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=gemini_neon_eval_readme_docs)
