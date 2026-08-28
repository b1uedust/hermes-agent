# Temporary vLLM Output-Cap Retry Fix

Created: August 28, 2026
Status: Temporary operational pin
Fork: `git@github.com:b1uedust/hermes-agent.git`
Branch: `fix-output-cap-clamp-retry`
Tag: `temp-output-cap-clamp-fix-20260828`

## What this is

This fork carries a narrow Hermes patch for one specific failure mode seen on OpenAI-compatible backends such as vLLM.

The problem was reproduced against a real vLLM endpoint serving `qwen3.8-27b-nvfp4-64k`.

Typical failure sequence:

1. Hermes sends a request.
2. The backend rejects it because the request effectively asks for too many output tokens.
3. Hermes computes a smaller retry cap.
4. A later request-building step merges request overrides and expands `max_tokens` back to `65536`.
5. The backend rejects the retry again.
6. Hermes loops until retries or compression attempts are exhausted.

User-visible symptom:

- repeated `HTTP 400` errors saying the model maximum context length is `65536`
- repeated reports that `65536` output tokens were requested even after Hermes said it would retry lower
- eventual `Max compression attempts reached`

## What caused it

Hermes has a legitimate retry path that temporarily lowers output tokens after the backend rejects a request for being too large.

That temporary lowered value was stored, but on the OpenAI-compatible chat-completions path a later merge of `request_overrides` could restore a larger `max_tokens` value. In the reproduced case, that meant the retry body could bounce back to `65536` instead of keeping the smaller safe retry cap.

The bug is not that Hermes retries. The bug is that a clamp retry was not treated as authoritative all the way to the final request body.

## What this patch changes

This patch is intentionally small.

It adds a retry reason marker for the specific "output cap was clamped after backend rejection" case, threads that reason through request construction, and re-enforces the clamped cap after request overrides are merged.

Behavior after the patch:

- clamp retries keep the reduced output cap
- if a configured `max_tokens` is lower than the computed retry cap, the configured lower cap wins
- ordinary non-clamp retry paths are left alone

This means the fix is targeted at the exact bad path instead of globally disabling overrides or changing unrelated retry behavior.

## Files changed

- `agent/agent_init.py`
- `agent/conversation_loop.py`
- `agent/chat_completion_helpers.py`
- `agent/transports/chat_completions.py`

## How this was tested

The fix was verified on August 28, 2026 in two ways.

1. Reproduction against a real vLLM endpoint.
   The failing pattern was observed directly: initial backend rejection followed by retries that wrongly returned to `65536` output tokens.

2. Focused runtime checks against this fork.
   Using the real Hermes virtualenv already present on the machine, the patched transport was exercised to confirm:
   - clamp retry + configured `max_tokens: 4096` + override `65536` => final request keeps `4096`
   - clamp retry + no configured cap + override `65536` => final request keeps the smaller computed clamp value
   - non-clamp path still allows ordinary override behavior

## Installation

Follow Hermes' current documented git-checkout approach rather than inventing a separate install layout.

Standard Hermes contributor-style layout from the current README:

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
cd "${HERMES_HOME:-$HOME/.hermes}/hermes-agent"
uv pip install -e ".[all,dev]"
```

To use this temporary fork pin instead of upstream, replace the checkout in that managed Hermes install directory with this fork and tag, then reinstall the editable package in place.

Example:

```bash
cd "${HERMES_HOME:-$HOME/.hermes}"
mv hermes-agent hermes-agent.upstream-backup-20260828

git clone git@github.com:b1uedust/hermes-agent.git hermes-agent
cd hermes-agent
git checkout temp-output-cap-clamp-fix-20260828
uv pip install -e ".[all,dev]"
```

If the machine already has the managed Hermes checkout and you prefer to repoint it instead of recloning:

```bash
cd "${HERMES_HOME:-$HOME/.hermes}/hermes-agent"
git remote set-url origin git@github.com:b1uedust/hermes-agent.git
git fetch --tags origin
git checkout temp-output-cap-clamp-fix-20260828
uv pip install -e ".[all,dev]"
```

After installation, verify on the real backend that previously reproduced the failure.

## Verification after install

Use the real Hermes session against the real vLLM endpoint.

Pass criteria:

- Hermes no longer repeats the same `65536` output-token request after saying it will retry lower
- the next retry keeps the reduced cap, or the configured lower cap such as `4096`
- the prior `HTTP 400` loop and `Max compression attempts reached` outcome do not recur for this failure mode

## Operational note

This tag is a temporary operational pin created on August 28, 2026.

Once upstream Hermes merges and releases an equivalent fix, switch back to upstream and remove the fork/tag override.
