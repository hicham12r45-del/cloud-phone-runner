# Cloud Phone v10.1
Compose app (minSdk 26, target 36). Start runs the `phone` workflow on GitHub Actions: Android emulator (Google Play image, API 34 x86_64) + a Python web remote + cloudflared tunnel. The app polls branch `phone-status` for the URL and shows it in a WebView (`/?t=<password>`).

Streaming: scrcpy-server 3.1 (raw H.264) -> WebSocket -> WebCodecs decoder in the page. Touch uses the scrcpy control socket (real down/move/up). Fallbacks: adb screenrecord H.264, then v5-style screencap polling (automatic if the WebView cannot decode H.264, or tap "Use images").
Server source: runner/phone_server.py + runner/page.html + runner/run.sh (all embedded in phone.yml).
Debug: the `phone-status` branch holds status.json, shot.png, server.log, scrcpy.log, diag.log, run.log (refreshed every 3 min).

v8 (weak connections): quality levels Min/Low/Medium/High (Auto by default, starts at Low). Auto watches client acks (extra delay beyond the best recent one) and steps down quickly / up slowly with backoff. A stats overlay shows fps, kbps, resolution, level and lag. Lagging clients skip to the next keyframe instead of buffering. Touch events are sent as 9-byte binary frames. The password is removed from the address bar after load (kept in sessionStorage and an HttpOnly cookie).

v9: Android version selector in the app (Android 16 / 15 / 14, default 16) passed to the workflow as the "android" input (API 36/35/34, google_apis_playstore, x86_64). scrcpy-server updated from 3.1 to 3.3.4 (3.3.3 fixed an immediate startup error on Android 16).

v10: persistent phone. On Stop (or timer end, or ~330 min hard limit) the emulator is powered off cleanly, its data partition (userdata-qemu.img, includes installed apps, accounts, files) is compressed with zstd, encrypted with the phone password (openssl aes-256-cbc, pbkdf2) and uploaded as release assets (<=1.9 GB parts) to release tag phone-save-<api>-<time> in this repo. One saved phone is kept per Android version; the old one is deleted only after the new upload completes. Start with "Restore saved" downloads, verifies (sha256 + password check) and unpacks it before use. The app Stop button now asks the phone (POST /api/stop through the tunnel) to save and exit; progress comes from status.json states saving/saved/save_failed/ended. Force stop cancels the run and loses unsaved changes.


v10.1: Start tunnel retries Cloudflare quick-tunnel startup up to three times, waits up to 45 seconds per attempt, includes cloudflared logs on failure, and publishes a clear failed status.

v11: experimental SOCKS proxy mode. "Start SOCKS proxy" runs the `proxy` workflow (no emulator): a password-protected SOCKS5 server on the runner exposed through a cloudflared quick tunnel (tcp). On the client: `cloudflared access tcp --hostname <host> --url 127.0.0.1:1080`, then SOCKS5 127.0.0.1:1080, user `phone`, password = phone password. GitHub's terms restrict using Actions as a proxy/VPN; use only on a throwaway account.
