# newspaper-brief

Mobile-first newspaper-style brief image skill for OpenClaw.

![newspaper-brief demo](assets/demo.png)

## What it does

`newspaper-brief` turns source content or existing summaries into a newspaper-style mobile long image.

Supported flows:
- raw article / chat log / notes -> summarize -> render
- existing summary / bullets -> render directly

Chinese trigger phrases included in the skill:
- `报纸模式`
- `做成报纸图`
- `按报纸样式输出`

## Files

- `SKILL.md` - OpenClaw skill definition
- `scripts/render_newspaper.py` - render JSON input to HTML and optional PNG
- `examples/ai-interface-sample.json` - sample payload

## Quick start

Render sample HTML + PNG:

```bash
python scripts/render_newspaper.py \
  --input examples/ai-interface-sample.json \
  --html demo.html \
  --normalized demo.normalized.json \
  --png demo.png
```

The script will try to use local Edge / Chrome for headless screenshot export.

## Notes

- v1 is mobile-first only
- HTML/CSS layout + browser screenshot pipeline
- bottom whitespace is auto-cropped after PNG export

## License

MIT
