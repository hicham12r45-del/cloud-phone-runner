# Cloud Phone v10.1
Compose app (minSdk 26, target 36). Start runs the `phone` workflow on GitHub Actions: Android emulator (Google Play image, API 34 x86_64) + a Python web remote + cloudflared tunnel. The app polls branch `phone-status` for the URL and shows it in a WebView (`/?t=<password>`).

Streaming: scrcpy-server 3.1 (raw H.264) -> WebSocket -> WebCodecs decoder in the page. Touch uses the scrcpy control socket (real down/move/up). Fallbacks: adb screenrecord H.264, then v5-style screencap polling (automatic if the WebView cannot decode H.264, or tap "Use images").
Server source: runner/phone_server.py + runner/page.html + runner/run.sh (all embedded in phone.yml).
Debug: the `phone-status` branch holds status.json, shot.png, server.log, scrcpy.log, diag.log, run.log (refreshed every 3 min).

v8 (weak connections): quality levels Min/Low/Medium/High (Auto by default, starts at Low). Auto watches client acks (extra delay beyond the best recent one) and steps down quickly / up slowly with backoff. A stats overlay shows fps, kbps, resolution, level and lag. Lagging clients skip to the next keyframe instead of buffering. Touch events are sent as 9-byte binary frames. The password is removed from the address bar after load (kept in sessionStorage and an HttpOnly cookie).

v9: Android version selector in the app (Android 16 / 15 / 14, default 16) passed to the workflow as the "android" input (API 36/35/34, google_apis_playstore, x86_64). scrcpy-server updated from 3.1 to 3.3.4 (3.3.3 fixed an immediate startup error on Android 16).


v10.1: Start tunnel retries Cloudflare quick-tunnel startup up to three times, waits up to 45 seconds per attempt, includes cloudflared logs on failure, and publishes a clear failed status.
