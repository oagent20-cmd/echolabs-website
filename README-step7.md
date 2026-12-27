# EchoLabs Step 7 upload
Upload ALL files/folders in this zip to GitHub repo oagent20-cmd/echolabs-website (Add file -> Upload files, drag everything, Commit). Cloudflare auto-deploys to test address.

Decisions applied 2026-12-27: email hello@echolabsmarketing.com; /now funnel kept with new form; content/footer kept as-is; Privacy Policy + Terms & Conditions + SMS Opt-In kept (read live 2026-12-27, Aug 2026 dates, placeholder/protected email -> hello@); fixes only: lorem ipsum replaced, capabality -> capability, social links -> real Facebook/Instagram @echolabs_1/TikTok @echolabsmarketing.

FORM (clean, no mailto pretzel): Contact + /now forms POST JSON via fetch to MAKE_WEBHOOK_URL constant at top of form script in contact-us.html and now.html. Payload includes source ("Website Contact page" or "/now funnel") so Telegram ping shows which door, plus name/email/phone/business/need/reach/message/consents.
TO CONNECT: create Make scenario Webhooks -> Custom webhook -> Telegram Bot (same bot/chat as lead alert), copy webhook URL, replace PASTE_MAKE_WEBHOOK_URL_HERE in BOTH files (or give URL to Muse to wire + rezip). Until wired, form shows fallback message to email hello@echolabsmarketing.com; it does not open visitor email app and does not use GHL.
