# Loader

1. Set `PANDA_DATA_USERNAME` / `PANDA_DATA_PASSWORD`
2. `python 开发产物/scripts/test.py`
3. `python 开发产物/scripts/run_production.py --start 20260501 --end 20260914`
4. Read `生产产物/数据库.parquet` + `回测报告.html`

## Runtime entrypoints

Keep the whole repository together. Read [SKILL.md](../SKILL.md) first and use [skill.yml](../skill.yml) for the CLI paths. Run commands from the repository root unless a step explicitly changes directories.

- Codex uses the root declaration and [OpenAI metadata](openai.yaml).
- Claude Code can load the root declaration and follow the development instructions in [开发产物/SKILL.md](../开发产物/SKILL.md).
- Cursor can load the [Cursor rule](cursor-rule.mdc) with the root declaration.
- For Hermes and OpenClaw, register the repository directory as a skill and use the root declaration. Keep all relative paths intact.

Use only authorized data. Keep credentials outside the repository and request explicit approval before making external calls.
