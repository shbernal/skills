---
name: codex-image-generation
description: >
  Generate (or edit) images from the terminal via the Codex CLI's built-in image tool,
  riding a ChatGPT subscription (no OpenAI API key). Use whenever a task needs a raster
  asset produced by Codex — portraits, icons, illustrations, backgrounds, logos, textures,
  photo edits/cutouts — or when a repo's asset generator shells out to `codex exec` for
  images. Encodes the invocation that actually works and the silent-failure traps to avoid.
disable-model-invocation: true
---

# Codex image generation

Codex ships a `image_generation` feature (stable, on by default). During a `codex exec`
turn the model can call its built-in image tool, write a PNG, and copy it to a path you
name. Auth is ChatGPT OAuth from `~/.codex/auth.json` — **no API key, no per-image billing.**

## The one command that works

```bash
codex exec \
  --skip-git-repo-check \                 # don't refuse outside a git repo
  --sandbox workspace-write \             # allow writing the PNG (and the store→dest copy)
  -m gpt-6.1-sol \                        # pin the model — see references/models.md
  -c model_reasoning_effort=high \        # pin the reasoning level too
  -C /abs/out/dir \                       # working directory
  "Generate an image: <prompt>. Save it as /abs/out/dir/name.png and report the path."
```

Codex generates into its own store, then copies to the path you pinned. Verify success by
checking the **file exists**, never by exit code (see traps).

**Always pass `-m` and the effort override, unless the user asks for a different model.**
Without them the run inherits whatever `model` is in `~/.codex/config.toml`, which drifts
per machine and over time. The model roster changes regularly — `references/models.md` is
the single place that records the current slugs and the pinned default, so update that
file (not scattered examples) when the names move.

## Non-negotiable rules (each maps to a real failure we hit)

1. **Codex needs a controlling TTY — give it one.** Its image tool **silently no-ops when
   stdio is piped or the process is detached**: it exits 0 with no error, no file, not even a
   store entry. This is the single most confusing trap — a batch "succeeds" (exit 0) and
   produces zero images. The shell flavor (`bash -c` vs `bash -lc`) is irrelevant; the TTY is
   what matters.
   - **Interactive terminal:** just run it foreground — it inherits your TTY. Do **not**
     background/detach it, and do **not** redirect all stdio to a file/pipe.
   - **From a script (Node, etc.):** spawn with **`stdio: 'inherit'`** so Codex inherits the
     parent terminal's TTY — `spawn('codex', args, { stdio: 'inherit' })`. A bare
     `execFile('codex', args)` (default piped stdio) is exactly the failing case. If the
     parent itself has no TTY (CI, a detached job), allocate a pty (`script -qec '…' /dev/null`
     or a pty lib) — otherwise Codex will no-op.
   - Trade-off: `stdio: 'inherit'` means you can't capture Codex's transcript; judge success
     by the output file (rule 4), not by scraping stdout.

2. **One image per `codex exec` call. Never ask for several in one prompt.** Loop over your
   subjects and make a separate call for each, awaiting one before the next (image runs are
   heavy and rate-limited). Pin a distinct absolute output path per call.

3. **Pin an explicit absolute output path in the prompt** (`Save it as /abs/.../name.png`).
   Without it, Codex only saves into its store and reports that path.

4. **Trust the file, not the exit code.** `codex exec` returns 0 on: expired auth, refusals,
   and detached no-op runs. After each call, assert the pinned PNG exists (and is a real
   PNG: `file x.png`). If it's missing, treat the run as failed and diagnose — do not report
   success.

5. **Verify identity visually.** When a run produces multiple candidates or you recover from
   the store, actually look at the image (read/open it). File size is not identity — you can
   easily copy the wrong file (e.g. grab a later, unrelated generation).

## Failure modes → fixes (observed)

| Symptom | Cause | Fix |
| --- | --- | --- |
| Every call exits 0, **no files, empty store** | No controlling TTY: piped stdio (bare `execFile`/`spawn`) or a detached/backgrounded run | Give Codex a TTY — foreground run, or `spawn(…, { stdio: 'inherit' })`; never `run_in_background` for image gen |
| `ERROR: refresh token ... already used / token_expired`, still exit 0 | ChatGPT OAuth expired | User runs `codex login` (interactive — you can't do it for them), then retry |
| Image is in the store but pinned path is empty | Run timed out **after** generating, **before** the copy step | Recover from store (below); give a generous timeout (each image ~1–3 min) |
| Wrong picture at the destination | Blindly copied "newest store file" — a later/parallel run's image | Copy the specific store file from *this* run's transcript, or the newest **created after this call started**, then verify visually |
| Object images work, people don't (or vice-versa) | Usually **not** a content policy issue — recheck rules 1–4 first | Reproduce a single foreground `bash -lc` call and read its full transcript before blaming the prompt |
| `No prompt provided. Either specify one as an argument or pipe the prompt into stdin.` | `-i/--image` is variadic and swallowed the prompt as another filename | Put `--` between the last `-i` file and the prompt |
| A `.gif` arrives, but the transcript shows `GIF output is not enabled for this request` | Server hasn't enabled GIFs for the account yet; Codex stitched one together from a sprite sheet | Treat it as a fallback rather than a native GIF (see Animated GIFs) |
| Same script, different behaviour on another machine or after a config change | No `-m`, so the run inherited the local `config.toml` default, which drifts | Pin `-m` + `model_reasoning_effort`; check the slug against `references/models.md` |

## Recovering an image from the store

Codex writes originals to `~/.codex/generated_images/<session-uuid>/<image>.png` (honor
`$CODEX_HOME` if set). The filename shape has changed across CLI versions — older runs are
`ig_<hash>.png`, current ones are `exec-<call-uuid>.png` — so **match on `*.png` and on
mtime, never on a name prefix**. The transcript prints the exact `cp` it ran; prefer that path.
To recover after a cut-off run, capture the newest store file created **after** you started
the call (not just the global newest), then verify it visually:

```bash
START=$(date +%s)
codex exec --skip-git-repo-check --sandbox workspace-write \
  -m gpt-6.1-sol -c model_reasoning_effort=high -C "$D" \
  "Generate an image: <prompt>. Save it as $D/name.png and report the path." || true
if [ ! -f "$D/name.png" ]; then
  NEW=$(find "${CODEX_HOME:-$HOME/.codex}/generated_images" -type f -name '*.png' \
        -newermt "@$START" -printf '%T@ %p\n' | sort -nr | head -1 | cut -d' ' -f2)
  [ -n "$NEW" ] && cp "$NEW" "$D/name.png"   # then READ name.png to confirm it's the right subject
fi
```

## Preflight & auth

```bash
codex features list | grep image_generation   # -> stable   true (global flag, not per-model)
# Auth lives in ~/.codex/auth.json (auth_mode: chatgpt). If expired, the USER must:
#   codex login        # interactive OAuth; suggest they run it with a `!` prefix in Claude Code
```

`references/models.md` holds the current model roster, the pinned default, and the command
that re-reads the roster from Codex's local cache. Check it whenever a `-m` slug is
rejected — the names turn over often.

## Editing an existing image (vision in → image out)

Feed inputs with `-i/--image` and ask for the edit (try-on, object remove/replace, relight,
transparent cutout, style transfer, multi-image composite, sketch-to-render).

**`-i` is variadic (`--image <FILE>...`), so it will eat the prompt.** Terminate the image
list with `--` before the prompt, or the run dies with `No prompt provided. Either specify
one as an argument or pipe the prompt into stdin.` — a fast, loud failure, but a confusing
one if you assume the image tool is at fault:

```bash
codex exec --skip-git-repo-check --sandbox workspace-write \
  -m gpt-6.1-sol -c model_reasoning_effort=high -C "$D" \
  -i /path/in.png -- \
  "Replace the background with a transparent cutout. Save as $D/cutout.png."
```

## Animated GIFs (not available yet)

The image tool can return a looping GIF (2–16 frames; 9 frames at 200 ms by default) behind
the `image_generation_animation` feature, which is `under development` and off by default.
Turn it on per run with `-c features.image_generation_animation=true`, ask for a GIF, and
pin a `.gif` path.

As of `codex-cli 0.169.0` (2026-11-16) the client accepts the flag but the server refuses:
`image generation failed: http 400 … "GIF output is not enabled for this request."` Codex
then **fakes it without saying so up front**: it draws a sprite sheet as a PNG, slices it
with PIL into a GIF, and exits 0. The pinned `.gif` exists and is a real GIF, but it came
from a still image, not from the tool's animation. Grep the transcript for that 400 before
you treat a GIF as native. To edit a GIF, hand in a sprite sheet of its frames with `-i`,
never the GIF itself.

## Prompt quality

Keep a shared style suffix across a set for consistency (lighting, framing, mood, "no text,
no watermark"). Describe subject, composition, background, and mood explicitly; one subject
per image. Deterministic paths + one subject per call = a reviewable, regenerable asset set.
