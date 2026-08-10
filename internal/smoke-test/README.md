# Internal smoke-test

Internal release-regression workflow for the **Shisa AI Tools** plugin.

> This directory is **not user-facing**. It exists to automatically verify the
> Tools plugin nodes on every release. Do not present it as a sample app.

## What it verifies

```text
Start
  → List TTS Voices            (dynamic, Japanese + WAV)
  → Select Dynamic Voice       (Code node, flattens Dify output)
  → Generate Speech            (native WAV, no transcoding)
  → Transcribe Audio (full)    (all documented optional ASR parameters)
  → Transcribe Audio (blank)   (omits optional fields → API defaults)
  → Translate Text             (Japanese → English)
  → End
```

## Verified baseline

- Dify Cloud run: `297e1a02-1438-4fcb-a1e0-85cb80bd5070` (status: succeeded, 8 steps).
- Hotwords are proven effective: with hotwords the transcript is
  `Shisa AIの音声認識と音声合成をテストします。` (confidence 1.0); with API
  defaults it degrades to `C3AIの…` (confidence 0.9956).

## Keeping this DSL honest

- Re-import this DSL into the target Dify version, run it, then re-export.
- Commit only the re-exported baseline here, never a hand-edited version, so the
  file stays byte-for-byte what Dify produced.
