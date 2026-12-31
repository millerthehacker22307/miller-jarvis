# Charco Assistant — update hosting

Ye folder Miller ke Charco voice assistant (Android) ke remote config aur
self-update ke liye hai.

- `config.json` — app har start par yahan se config padhta hai. Naye app,
  alias ya jawab yahan badalne se bina naya APK download kiye phone par
  pahunch jate hain.
- `charco-assistant.apk.b64` — latest APK base64 text me (GitHub par binary
  push nahi hota). App update ke time ise download karke decode karta hai
  aur install prompt dikhata hai.

Config URL (app me baked):
https://raw.githubusercontent.com/millerthehacker22307/miller-jarvis/main/charco-assistant/config.json
