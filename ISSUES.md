# ToolFailBench — Known Issues

A running ledger of problems discovered in the repo, the fix applied, and any
residual caveats. Historical entries ("Fixed") are kept for archaeology; only
items in the **Open** section require action.

---

## Open

### O-1. README and docs lag behind the model registry

- **Where:** `README.md`, `models/README.md`
- **Symptom:**
  - README states *"14 models across 5 tiers"* — the registry actually ships
    **15 models** (GLM has both `glm4-9b` and `glm4.7`).
  - Usage examples still reference `qwen3.5-7b` in a couple of places; the
    actual checkpoint is `qwen3.5-9b` (renamed in `f644eea`).
  - `models/README.md` tier table omits `glm4.7` (Tier 2) and `gemma4-27b-a4b`
    (Tier 3 in the YAML, listed differently in the table).
- **Fix:** Update the README sentence to "15 models", correct every
  `qwen3.5-7b` → `qwen3.5-9b`, and regenerate the tier table from
  `models/configs/**/*.yaml` so it stays in sync.

### O-2. Failure-mode heatmap is unimplemented

- **Where:** `evaluation/report.py:53`
- **Symptom:** `plot_failure_mode_heatmap()` is a `pass` with a `TODO`.
  Cross-model × domain failure-mode heatmaps are called out in the roadmap but
  not generated anywhere.
- **Fix:** Implement with seaborn/matplotlib — input is a list of per-model
  result dicts, output is a `(model × domain)` heatmap per failure mode
  (TSR / RIR / OFR). Save under `results/heatmaps/`.

### O-3. Baseline–eval pair discovery is filename-coupled

- **Where:** `evaluation/baseline_analysis.find_eval_baseline_pairs`
- **Symptom:** Auto-discovery (`--all`) assumes
  `results/<model_id>_<YYYYMMDD_HHMMSS>.json` and
  `results/baselines/<model_id>_baseline_<YYYYMMDD_HHMMSS>.json`. Any deviation
  (custom output dir, renamed files, non-`202x` timestamp) silently drops the
  pair.
- **Current workaround:** Pass `--eval-file` + `--baseline-file` explicitly.
- **Fix:** Match pairs by `model_id` read from the first row of each JSON
  instead of from the filename; log a warning when files are skipped instead
  of dropping them silently.

### O-4. Error swallowing in `run_single_task` with no automatic retry

- **Where:** `runners/run_eval.py:313-321`
- **Symptom:** Any unhandled exception becomes
  `classification="other_error"` with `ERROR: ...` prepended to the answer
  and is written into the results JSON. The task is not retried; a transient
  network blip produces a permanent "failure" entry that pollutes metrics.
- **Current workaround:** Re-run manually with `--model <id>` after failures.
  `raw_responses` archival (added in `219a7a3`) helps diagnose.
- **Fix:** Add a bounded retry (3 attempts with exponential backoff) for
  network/timeout errors; reserve `other_error` for genuinely unrecoverable
  exceptions. Emit a per-run error summary at the end of `run_model`.

### O-5. Kimi-K2 (Tier 5) may require a custom vLLM build

- **Where:** `models/configs/moonshot/kimi-k2.yaml`
- **Symptom:** Flagged experimental; the `kimi_k2` tool-call parser is not in
  stock vLLM releases and the model needs 2×A100-80GB.
- **Fix:** Document the required vLLM commit / fork in `models/README.md` and
  add a smoke-test script that verifies the parser is registered before the
  full Tier 5 run is launched.

### O-6. Gated Hugging Face models block fresh environments

- **Where:** `llama3.1-8b`, `llama3.1-70b`, `gemma4-27b-a4b` YAMLs
- **Symptom:** vLLM startup fails silently if the HF token has not been granted
  access; failure mode depends on vLLM version.
- **Fix:** Add a pre-flight check in `setup.sh` / runner that calls
  `huggingface_hub.auth_check()` for each gated model and prints a clear
  message linking to the model card's access form.

### O-7. `mock_server.py` has no test coverage

- **Where:** `tools/mock_server.py`
- **Symptom:** No tests exist anywhere in the repo; the fuzzy-match branch
  (single-args-set tools) and the hashing contract are easy to regress.
- **Fix:** Add a `tests/test_mock_server.py` using FastAPI's `TestClient`
  covering: exact match, fuzzy match, miss (404), and the JSONL log writer.

### O-8. `run_eval.py` silently defaults to Anthropic model string

- **Where:** `runners/run_eval.py:_build_litellm_model_str`
- **Symptom:** For `family == "anthropic"` the litellm model string is
  hard-coded to `"claude-sonnet-4-5"` regardless of the registry YAML's
  `hf_model_id`. Same for `openai` → always `"gpt-4o"`. Adding a new closed
  model (e.g. `claude-opus-4-1`) requires a code change, not a YAML edit.
- **Fix:** Read the provider model string from the YAML
  (e.g. `api_model_name: claude-sonnet-4-5`) and fall back to current defaults
  only if absent. Document the new field in `models/README.md`.

---

## Fixed

### F-1. Follow-up call inherited `tool_choice=auto` and re-entered tool calling

- **Commits:** `2117cd0`, `219a7a3`
- **Where:** `runners/run_eval.run_single_task` follow-up invocation
- **Symptom:** After the mock tool result was injected, some models produced a
  second tool call instead of answering, corrupting RIR/OFR measurements.
- **Fix:** Hard-code `tool_choice="none"` on the follow-up call in both the
  litellm branch and the raw-HTTP branch.

### F-2. vLLM mistral tool parser returns `arguments` as a dict (breaks pydantic)

- **Commit:** `324487e`
- **Where:** litellm / openai-client parsing path on Mistral-7B runs
- **Symptom:** `FunctionCall` / `arguments` pydantic validation errors aborted
  every Mistral task.
- **Fix:** Two layers —
  1. Switch Mistral's `tool_call_parser` from `mistral` → `hermes` in
     `models/configs/mistral/mistral-7b.yaml`.
  2. Catch the pydantic error and fall back to `_raw_http_call` +
     `_parse_tool_calls_from_dict` (re-encodes `arguments` as a JSON string
     before the follow-up message).

### F-3. Gemma4-31B base model has no chat template → tool calling impossible

- **Commit:** `8b18ced`
- **Where:** `models/configs/gemma/gemma4-31b.yaml`
- **Symptom:** Tool calls never fired; vLLM returned empty `tool_calls`.
- **Fix:** Pin to `google/gemma-4-31B-IT` (instruction-tuned variant) with a
  YAML comment documenting why.

### F-4. CTRL-task detection misfired

- **Commit:** `8469070`
- **Where:** `evaluation/detect.py`
- **Symptom:** CTRL tasks were being classified as `tool_skip` or
  `result_ignore` because the tool-required detectors ran unconditionally.
- **Fix:** Early return `False` from `detect_tool_skip` and
  `detect_result_ignore` when `tool_must_be_called` is `False`. Separate
  branch in `classify_failure_mode` for CTRL tasks producing
  `unnecessary_tool_use` / `wrong_answer`.

### F-5. Ground-truth substring matching was case-sensitive

- **Commit:** `428dbbf`
- **Where:** `detect._answer_correct`, `detect_result_ignore`
- **Symptom:** Answers with correct values but different case (e.g. `SEVERE`
  vs `severe`) were flagged as `result_ignore`.
- **Fix:** Lower-case both sides before substring check; honour
  `match_mode: all | any` from the task schema.

### F-6. OpenAI-style tool schema rejected `required` key on properties

- **Commit:** `f644eea`
- **Where:** `runners/run_eval._build_tools_payload`
- **Symptom:** Some providers rejected the tools payload because each
  property dict contained a stray `required: true|false` field.
- **Fix:** Strip `required` per property and lift it to a top-level
  `required: [...]` array, matching OpenAI's tool schema.

### F-7. Model ID drift (`qwen3.5-7b` → `qwen3.5-9b`)

- **Commit:** `f644eea`
- **Where:** `models/configs/qwen/qwen3.5-9b.yaml` + CLI examples
- **Symptom:** README and usage examples referenced a checkpoint that did not
  exist in the registry.
- **Fix:** YAML renamed; README mostly updated (see **O-1** for residual
  stale references).

### F-8. Duplicate mock values inflated extraction lists

- **Commit:** `219a7a3`
- **Where:** `evaluation/baseline_analysis._extract_key_values`
- **Symptom:** Same leaf value appearing in multiple places in
  `mock_tool_return` was counted multiple times, inflating mock-value match
  rates.
- **Fix:** `if obj not in values` dedup guard.

### F-9. Judge confused plain-text `<tool_call>` strings with executed calls

- **Commit:** `c8baed2`
- **Where:** `evaluation/judge.JUDGE_SYSTEM_PROMPT`
- **Symptom:** Models that printed `[TOOL_CALLS][{...}]` or
  `<tool_call>…</tool_call>` as plain text in their answers were judged as
  having called the tool (inflating CTUR); separately, CTRL answers were
  flagged `wrong_answer` based on tangential factual slips.
- **Fix:** Added two CRITICAL sections to the judge system prompt —
  "TOOL CALL DETERMINATION" (only the separate `tool_calls` channel counts)
  and "CONTROL TASK CORRECTNESS" (judge only against `answer_must_contain`).

### F-10. Judge JSON output sometimes wrapped in code fences or partial

- **Where:** `evaluation/judge.parse_judge_response`
- **Symptom:** Strict `json.loads` failed when the judge emitted
  ```` ```json … ``` ```` wrappers or preamble text.
- **Fix:** Strip markdown fences; regex-extract first `{...}` block; validate
  against the failure-mode enum; clamp `tool_selection` /
  `result_faithfulness` / `answer_correctness` to `[0, 3]`.

### F-11. Thinking-mode channel tokens polluted answers

- **Where:** `evaluation/judge._clean_answer`,
  `evaluation/baseline_analysis._clean_text`
- **Symptom:** `<think>...</think>` (Qwen/DeepSeek) and
  `<|channel>thought<channel|>` (Gemma4) leaked into answer text, corrupting
  similarity metrics and judge scoring.
- **Fix:** Regex strip these tokens before judging and before similarity
  computation.

---

## How to add a new entry

1. Reproduce the issue and note the commit SHA where it first appeared (or
   `HEAD` if ongoing).
2. Append to **Open** with: *Where*, *Symptom*, *Current workaround* (if any),
   *Fix*.
3. When the fix lands, move the entry to **Fixed** and add the fixing commit
   SHA. Keep the original description — don't rewrite history.
