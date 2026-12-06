MESSEGE API v3 — email login & signup
=====================================
Upload ONLY server.js and package.json to the top level of your GitHub repo (replace the old ones).
No public folder, no npm install. Render: Build Command = echo ok   Start Command = node server.js

HOW LOGIN WORKS
- Sign up with email + password -> 6-digit code emailed -> verify -> signed in (30-day session).
- Sign in, sign out, and "Forgot password" (code by email) all included.
- Passwords are stored hashed (scrypt). Dashboard (/app) and the API need a login.

WHO CAN SIGN UP (important — your WhatsApp number is shared by everyone who logs in)
- Default: the FIRST person to sign up becomes the owner, then sign-ups close.
- Set ADMIN_EMAIL to your email so only you can be first (recommended).
- ALLOWED_EMAILS = comma list of emails or @domains, e.g.  me@gmail.com,@mycompany.com
- ALLOW_PUBLIC_SIGNUP=true lets anyone register (they can then send from YOUR WhatsApp number).

SEND EMAILS (free) — pick ONE
A) Brevo (recommended, 300/day, no domain needed)
   1. Create a free account at brevo.com.
   2. Senders, Domains & IPs -> Senders -> add your email and click the verification link they send.
   3. SMTP & API -> API Keys -> generate a key.
   4. Render env:  BREVO_API_KEY = that key   EMAIL_FROM = Messege Api <your-verified-email>
B) Resend: RESEND_API_KEY + EMAIL_FROM (free plan can only email YOUR OWN address until you verify a domain).
If no email service is set, codes are printed in Render > Logs (fine for the owner's first sign-up).

RENDER ENVIRONMENT VARIABLES
ADMIN_EMAIL, BREVO_API_KEY (or RESEND_API_KEY), EMAIL_FROM, WHATSAPP_TOKEN, PHONE_NUMBER_ID
Optional: SESSION_SECRET (any long random text), ALLOWED_EMAILS, ALLOW_PUBLIC_SIGNUP, DATA_DIR

IMPORTANT — SAVED ACCOUNTS ON FREE RENDER
Accounts are saved in a file. Render's FREE plan wipes files on every redeploy/restart, so accounts
can disappear and you would simply sign up again (set ADMIN_EMAIL so only you can). To keep accounts
permanently, add a Render Disk (paid) mounted at /var/data and set DATA_DIR=/var/data.

Pages: /  (home)   /login   /app (dashboard)   /healthz
