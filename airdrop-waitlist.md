# Skill: Airdrop/Waitlist Email Registration

## Trigger
User gives a URL to register for airdrop or waitlist.

## Flow
1. browser_navigate to target URL
2. browser_snapshot — identify email input field and submit button by label/type
3. browser_click email field → browser_type agent email
4. browser_click submit button
5. browser_snapshot — check for success message or redirect
6. If email verification needed:
   - Login Google via Camoufox + TOTP from ~/.hermes/credentials/google/auth.env
   - browser_navigate https://mail.google.com/mail/u/0/#search/from%3A[sender-domain]
   - JS click first email: document.querySelectorAll('tr.zA')[0].click()
   - browser_snapshot — find verification link
   - browser_navigate to verification link
7. Screenshot final state as proof

## Recovery
- field not found by ref → JS fill: document.querySelector('input[type="email"]').value = 'email'
- session expired → re-login autonomously
- captcha/wallet/sign → STOP and report

## Output
Status: success/blocked/failed
Proof: final URL or screenshot description
