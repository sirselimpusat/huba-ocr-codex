# Huba OCR Codex

A local-first Chrome extension for OCR-assisted and pixel-based browser automation. The included adapter follows the Reel In fishing interface in Telegram Web; its components can be forked and adapted for other interfaces.

**Community edition 1.0.21**, based on the personal 1.0.20 version. Independent community project; not affiliated with Telegram or the game developers. The current UI is Turkish. Translations and new adapters are welcome.

## Install in Chrome

1. Download [huba-ocr-codex-1.0.21.zip](https://github.com/sirselimpusat/huba-ocr-codex/raw/refs/heads/main/huba-ocr-codex-1.0.21.zip) and extract it.
2. Open `chrome://extensions` and enable Developer mode.
3. Choose Load unpacked and select the extracted folder containing **manifest.json**.
4. For incognito use, enable Allow in incognito in the extension's Details page.
5. Open https://web.telegram.org and the game, then click the extension icon.

Chrome 118 or later is required. This is a GitHub distribution, not a Chrome Web Store listing. No EXE, APK, local server or companion application is required.

## Included game example

- **CAST seç**: select the center of the Cast/Reel button. Selection itself does not click the game.
- The tracking strip is estimated from the game frame. **Şeridi düzelt** selects the actual green/marker strip when necessary.
- **Av dönemi**: Tümü (all), Night, Morning, Day or Evening. Choose before starting. This gates new Casts only: an existing round and Collect can finish in the following period. Tümü skips period OCR.
- **Otomatik başlat** repeats rounds; **Tek av başlat** completes one round; **Bitir** stops.
- **Collect otomatik** applies in both modes. Counters count applied commands, not independent confirmation of server-side rewards.
- **Yeşil içinde: 25 ms bas-bırak** is experimental and disabled by default. Start with it off. Requested timing is not guaranteed end-to-end timing.
- Keep the game visible and focused. Moving/resizing, changing zoom or scrolling can require reselecting controls.
- Shortcuts: Alt+Shift+Q automatic, Alt+Shift+A single round, Alt+Shift+S stop. Configure them in Chrome's extension-shortcuts page.

## Local diagnostics

Logging is **off by default**. Enable **Yerel log tut** to keep up to 20,000 events in extension memory, then use **Log indir** to save JSONL. Old events are dropped at the cap; the export reports the dropped count. Unsaved memory may be lost when Chrome suspends or restarts the extension. Turning logging off stops new events; existing events stay available for export.

No diagnostic data is uploaded. No localhost helper is used. Logs contain timing, selected coordinates, classifications, periods and command outcomes, but no screenshots, raw OCR text, chats or credentials. See [PRIVACY.md](PRIVACY.md).

## Reuse and contribute

The complete editable source, vendor files, tests and packaging script are in [huba-ocr-codex-source-1.0.21.zip](https://github.com/sirselimpusat/huba-ocr-codex/raw/refs/heads/main/huba-ocr-codex-source-1.0.21.zip). Extract this archive first; the paths below refer to its contents. You may fork this repository and expand the source archive into your fork to develop new adapters.

The adapter is a working example, not a recorder that automatically understands every website. Other workflows require their own geometry, recognition and action rules.

| File | Responsibility |
|---|---|
| extension/pc-core.js | Pixel segmentation and geometry |
| extension/narrow-control.js | Delay-aware target control |
| extension/period-gate.js | Period parsing and start gating |
| extension/exe-flow.js | Round state machine and classifications |
| extension/collect-button.js | Candidate button and result-card checks |
| extension/exe-engine.js | OCR and frame orchestration |
| extension/background.js | Chrome capture/input and local diagnostics |
| extension/panel.js | Controls, selection and counters |

The current background and panel target Telegram Web. For other sites, add an explicit adapter and site validation rather than removing every site check. New examples should be opt-in and explain their affected controls.

Run `npm test` with Node 18+ for dependency-free checks. See [CONTRIBUTING.md](CONTRIBUTING.md). Browser integration and game outcomes require additional testing; passing unit tests does not guarantee a win rate.

Build an install ZIP with `python scripts/package.py`, then load its extracted folder in Chrome.

## License

Original extension code is MIT licensed. Bundled OCR libraries and language data retain their upstream licenses. Preserve [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the license files in extension/vendor.
