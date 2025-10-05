# Autofill Privacy CTF

**Summary**  
Autofill Privacy CTF is a safe, local Capture-The-Flag (CTF) lab that demonstrates client-side privacy and UI mistakes: browser autofill misuse, hidden-field leakage, and weak CAPTCHA patterns. The lab uses **synthetic data only** and runs in an isolated Docker sandbox. This project is strictly educational — do not use these techniques against real users or external systems.

---

## What we are going to perform (participant activities)
1. **Explore the sandbox** — inspect the provided web app and test accounts using browser devtools only.  
2. **Discover vulnerabilities** — identify intentionally placed issues such as sensitive values in hidden inputs, misused `autocomplete` attributes, and a client-only CAPTCHA.  
3. **Produce safe PoCs** — within the lab, demonstrate each issue using only the provided dummy accounts and data (screenshots or short scripts that run only in the sandbox).  
4. **Implement fixes** — submit secure code changes or configuration updates that remediate the issues (HTML/server-side fixes, secure cookie flags, CSP, server-verified CAPTCHA).  
5. **Write a short report** — document findings, the PoC, the fix, and why the fix is secure.  
6. **Submit flag(s)** — for each challenge, provide the flag format and evidence as described in the challenge.  
7. **Presentation / review** — optionally present results to organizers and discuss defensive takeaways.

---

## Included challenges
- **Hidden Treasure** — find a dummy token stored in a hidden input and submit the corresponding flag.  
- **Autofill Misuse** — show how browser autofill can leak profile data in an iframe/incorrect form context.  
- **Mock CAPTCHA** — replace a weak client-only CAPTCHA with server-side verification and submit proof.

---

## Deliverables
- Proof-of-concept (PoC) demonstrating the issue (sandbox-only).  
- Patch or code snippet implementing the fix.  
- Short writeup (max ~500 words) explaining the vulnerability and mitigation.  
- Flag submission(s) per challenge format.

---

## Scoring (example)
- Discovery: 20 points  
- PoC / Repro: 30 points  
- Fix + Writeup: 50 points

---

## Setup & quick start
1. Install Docker (local machine).  
2. Clone this repo and run `docker-compose up` (the lab is configured to be local-only).  
3. Use the provided test account credentials (in `/seed/accounts.md`) — **do not** add or use real accounts.  
4. All testing must remain inside the sandbox.

(Full setup instructions and Dockerfile are in `/docs/setup.md`.)

---

## Rules & scope
- **Allowed:** testing only on the provided lab environment and seeded test accounts.  
- **Forbidden:** attacking external systems, other participants, or exfiltrating real user data.  
- Report any unexpected issues to the organizers immediately.

---

## Defensive tips (for teaching)
- Never store secrets in client-side hidden fields — keep them server-side.  
- Use `HttpOnly`, `Secure`, and `SameSite` cookie attributes.  
- Validate CAPTCHA server-side; do not trust client-only checks.  
- Use `Content-Security-Policy` and `X-Frame-Options` to reduce exfiltration risks.  
- Apply least-privilege data exposure: only send to the client what is strictly necessary.

---

## Contact
Organizer: `organizer@example.com`

**Legal / Ethical:** This lab is for education and defense. Do not use these techniques on real systems or people.
