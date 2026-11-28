# My Casino — virtual-play starter

This is a static, mobile-friendly casino-style demo. It includes slots, crash and roulette simulations, a local demo wallet, and activity history.

## Run it
Open `index.html` in a browser, or upload the folder to a static host.

## Publish it free (static demo)
1. Create a GitHub account at https://github.com/
2. Create a new public repository, for example `my-casino-demo`.
3. Upload `index.html` and this README.
4. In the repository, open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. GitHub Pages will show the public website address when deployment finishes.

Alternative: import the repository into https://vercel.com/ and deploy it as a static site.

## Important limitations
- This is a front-end demo only. Balances are stored in the visitor's browser (`localStorage`), not in a secure shared database.
- It has no real user authentication, server-side wallet, administrator roles, payments, cash-outs, or real-money gambling.
- Browser storage can be cleared or edited by the visitor. Do not treat demo balances as money or prizes.
- Do not add deposits, withdrawals, prizes, or real-money wagering without obtaining specialist legal advice and all required licences/approvals for each market. New Zealand's online casino licensing regime and advertising rules need to be checked before offering gambling to NZ customers.
- Before adding accounts, shared balances or admin tools, build a proper backend with server-side authentication, role-based access, database transactions, rate limits, audit logs, and security review. Never put database service-role keys or secrets in browser code.
