# Privacy and permissions

OCR runs locally with bundled JavaScript, WASM and English language data. There is no remote OCR/analytics endpoint, localhost helper or embedded authentication token.

- activeTab + scripting: show the panel and selectors on the user-selected Telegram Web tab after the toolbar action.
- debugger: capture frames and dispatch mouse input in that tab during a run. Chrome displays a debugging banner. Stop detaches the connection.
- offscreen: local Canvas/OCR processing in the extension document.
- downloads: export diagnostics when the user presses Log indir.

Frames may contain visible tab contents; processing stays in memory. Optional diagnostics are off by default. The bounded log is explicitly saved through Chrome's download dialog and never silently uploaded. Exports contain timings, classified states and selected control coordinates, not screenshots, raw OCR text, chats, tokens or profile data. Chrome/game pages retain their own network behavior.

Reloads, shutdown and service-worker suspension may discard unsaved logs. Disabling logging stops new records, leaving old records in memory for export. Review exported diagnostics before sharing them.
