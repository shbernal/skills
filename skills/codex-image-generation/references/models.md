# Codex models for image generation

**This file is the one place to edit when the Codex model roster changes.** `SKILL.md`
pins its model by name; if that name disappears from the roster below, fix both.

## Pinned default

```
-m gpt-6.1-sol -c model_reasoning_effort=high
```

Pass this on every image call **unless the user asks for a different model**. Pinning is
deliberate: without `-m`, the run silently inherits whatever `model` is set in
`~/.codex/config.toml`, so the same script produces different results on two machines —
or on the same machine after the user changes their default. Image runs are heavy and
rate-limited (rule 2 in `SKILL.md`), so an unnoticed model swap is expensive to debug.

## Roster

As of **2026-11-04**, `codex-cli 0.166.0`. Slugs, not display names, are what `-m` takes.

| Slug | Notes |
| --- | --- |
| `gpt-6.1-sol` | Latest workhorse model. **The pinned default.** Verified generating images on 2026-11-04; editing (`-i`) not yet verified. |
| `gpt-6-astra` | Frontier model for the most demanding work. Not verified for image generation. |
| `gpt-6.1-terra` | Balanced model. Not verified for image generation. |
| `gpt-6-sol` | Previous-generation workhorse. Not verified for image generation. |
| `gpt-6-luna` | Fast and affordable. Not verified for image generation. |
| `gpt-5.6-sol` | Older-generation workhorse. The previous pin; verified generating and editing images on 2026-08-04. |
| `gpt-5.6-terra` | Older balanced model. |
| `gpt-5.6-luna` | Older fast model. |

Reasoning levels accepted by `model_reasoning_effort`: `low`, `medium`, `high`, `xhigh`,
`max`, `ultra`. The `luna` models stop at `max` (no `ultra`). The skill pins `high`; the picture itself is drawn by the image tool, so
effort buys reliable prompt-following and cleanup work (the store→destination copy), not
image quality. Drop to `medium` if you are burning through the rate limit on a large set.

## Refreshing this table

The CLI caches the roster locally; read it rather than guessing at names:

```bash
python3 -c "
import json,os
p=os.path.join(os.environ.get('CODEX_HOME', os.path.expanduser('~/.codex')),'models_cache.json')
d=json.load(open(p))
print('cache fetched:', d['fetched_at'], '| cli:', d['client_version'])
for m in d['models']:
    if m.get('visibility')=='list': print(' ', m['slug'], '-', m['description'])
"
```

`visibility` filters out internal entries (e.g. `codex-auto-review`) that are real slugs
but not meant to be selected by hand. The cache refreshes on its own when Codex runs, so
if `fetched_at` looks old, make any `codex exec` call and read it again.

## Verifying a model can generate images

Model availability moves faster than the image tool's support for each one, so treat an
unverified model as unknown rather than assuming it works. The only trustworthy check is
a real generation — `codex features list | grep image_generation` reports the feature
flag, which is global and says nothing about the selected model:

```bash
D=$(mktemp -d)
codex exec --skip-git-repo-check --sandbox workspace-write -m <slug> -C "$D" \
  "Generate an image: a single red apple on a plain white background. Save it as $D/t.png and report the path."
file "$D/t.png"   # must report "PNG image data"; exit code proves nothing
```

Run it in a real terminal — piped stdio makes the image tool no-op silently (rule 1).
