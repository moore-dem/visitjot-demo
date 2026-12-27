# VisitJot demo

Password-protected phone demo of VisitJot. The app in `index.html` is encrypted (AES-256-GCM, key derived from the password with PBKDF2-SHA256, 600,000 iterations) and only opens with the password.
