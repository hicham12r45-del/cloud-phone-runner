# Cloud Phone v6
Compose app (minSdk 26, target 36). Start runs the `phone` workflow on GitHub Actions: Android emulator (Google Play image, API 34 x86_64) + a Python web remote + cloudflared tunnel. The app polls branch `phone-status` for the URL and shows it in a WebView (`/?t=<password>`).

Streaming: scrcpy-server 3.1 (raw H.264) -> WebSocket -> WebCodecs decoder in the page. Touch uses the scrcpy control socket (real down/move/up). Fallbacks: adb screenrecord H.264, then v5-style screencap polling (automatic if the WebView cannot decode H.264, or tap "Use images").
Server source: runner/phone_server.py + runner/page.html + runner/run.sh (all embedded in phone.yml).
Debug: the `phone-status` branch holds status.json, shot.png, server.log, scrcpy.log, diag.log, run.log (refreshed every 3 min).
