# Asset Vault

Asset Vault stores the logins of our organisation's service assets and our clients' assets in one place. It covers admin portals, servers, DLT, domains, payment gateways and the GitHub organisation.

- Its secrets are zero-knowledge encrypted, so they are hidden even from developers and server admins.
- Every grant and every removal goes through ISO approval.
- It keeps the ISO reports.

This is a **separate system**. It shares no code, menus, database, login or deployment with PM. The only links to PM are:

- Vault → PM: asset name, category, client and expiry date. Never URLs, usernames or passwords.
- Vault ← PM: the client list, read only.

## What is in this repository today

| Path | What it is |
|---|---|
| `prototype/index.html` | Clickable prototype with sample data. It has 5 logins (User, Committee, ISO, Management, Vault admin) and 27 screens, and opens on a guide page. |
| `docs/asset-vault-plan.html` | The agreed plan: encryption, dynamic templates, committees, ISO approvals, the GitHub rules, the AWS setup and the separate codebase. |

No real data is in this repository. The sample clients, people and passwords are made up. Never import the old spreadsheet.

## See the UI locally

**Option 1:** double-click `prototype/index.html`. It opens in your browser.

**Option 2:** run a local web server. This is closer to how the real app will run.

```bash
cd "D:/Antigravity/Logimax System/inhouse/asset-vault"
python -m http.server 5500 --directory prototype
```

Then open http://localhost:5500. Press Ctrl+C to stop the server.

Each option needs internet only for the fonts. Everything else is in the one file. If you want a fresh start, use "Reset demo" in the yellow bar. The data resets on every page reload.

## Plan of work

1. **Local folder + git** (done)
2. **Review the UI locally.** Note the corrections, and get management approval on the prototype.
3. **Corrections** in the prototype until the screens are final.
4. **Choose the stack** for the real app, and set up `backend/` and `frontend/` folders.
5. **Build the real app** screen by screen, against the plan.
6. **Security review**: encryption, 2FA, permissions checked on the server, audit log, the OWASP Top 10, and a dependency scan.
7. **Testing**: unit tests, a permission test for every role, and the end-to-end flows (request → approve → reveal, leaver, GitHub check).
8. **Deploy** to the separate AWS account (Mumbai) at the `vault.` subdomain, behind the VPN.

## Rules for this repository

- Never commit a password, key, token, `.env` file or real client data. `.gitignore` blocks the common ones; check `git status` before every commit anyway.
- Work on a branch, merge to `main` only after review. `main` is what gets deployed.
- One change per commit, with a message that says why.
