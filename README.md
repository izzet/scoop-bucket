# Scoop bucket

[Scoop](https://scoop.sh) bucket for:

- [QuotaBubble](https://github.com/izzet/quotabubble), a floating desktop widget that shows AI coding tool usage quotas
- [Oryc](https://github.com/izzet/oryc), a viewer for PDFs, images and Markdown, on your computer or over SSH

```powershell
scoop bucket add izzet https://github.com/izzet/scoop-bucket
scoop install izzet/quotabubble
scoop install izzet/oryc
```

Update with `scoop update quotabubble` or `scoop update oryc`. Scoop will not update Oryc while its bridge is running, so run `oryc bridge stop` first and `oryc bridge start` afterwards.

The manifest in `bucket/` is kept current automatically: a scheduled workflow checks each app's GitHub releases and updates the version and hash.
