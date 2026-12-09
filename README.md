# CRAB AI Lite

Mobile-first, static, read-only dashboard for public market data and public Ethereum address balance checks.

## Safety scope
- Public Binance and Bitget spot ticker endpoints only.
- Ethereum native balance via public JSON-RPC only.
- No exchange account login, API keys, private keys, seed phrases, keystore files, wallet signing, approvals, withdrawals, or trading.
- Wallet address is held only in the page's in-memory input; it is not written to local storage or sent to a project backend.

## Run
Open `index.html` in a modern browser, or publish the repository as a static site using GitHub Pages.

## Important
A successful GitHub commit does not itself enable GitHub Pages. The repository owner may need to enable Pages in repository Settings → Pages and choose GitHub Actions or the deployment source. Verify the public site URL before treating it as deployed.
