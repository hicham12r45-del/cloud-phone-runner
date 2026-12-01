# Cloud Phone runner

Created by the Cloud Phone app.

- `.github/workflows/phone.yml`: starts an Android emulator on GitHub Actions and streams it through a tunnel.
- branch `phone-status`: holds status.json (tunnel URL for the running phone), rewritten on each run.
