# Cloud Phone v5
Compose app (minSdk 26, target 36). Start runs the `phone` workflow on GitHub Actions: Android emulator + a small Python web remote (adb screencap/input, no VNC) + cloudflared tunnel. The app polls branch `phone-status` for the URL and shows it in a WebView (`/?t=<password>`).
Server source: runner/phone_server.py (also embedded in phone.yml). ASCII text only for typing.
