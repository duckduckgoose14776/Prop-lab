# PROP LAB

PROP LAB is a free-to-host player prop analysis starter app for NBA, NFL, NHL, WNBA and MLB.

## Current starter features
- Manual player, matchup, market, bookmaker line, projection and standard-deviation inputs
- Normal-distribution approximation for Over/Under probabilities
- Optional decimal odds and break-even comparison
- Local prediction history and settlement
- Basic accuracy dashboard
- JSON and CSV export/import

## Important limitations
This starter build does not fetch live fixtures, rosters, injuries, player statistics or bookmaker odds. The user must enter defensible projections and volatility estimates. Its probabilities are estimates, not validated forecasts or guarantees. Data is stored in the browser's local storage on the device being used.

## Deploy free with Cloudflare Pages
1. Upload `index.html` and this `README.md` to the root of the GitHub repository.
2. In Cloudflare, open **Workers & Pages** and choose **Create** → **Pages** → **Connect to Git**.
3. Authorise GitHub if prompted and select `duckduckgoose14776/Prop-lab`.
4. Select the `main` branch.
5. For a plain static HTML site, leave the build command blank and set the build output directory to `/` (or the repository root if the UI offers that choice).
6. Deploy.

Do not purchase a domain or paid plan for this starter deployment. Check Cloudflare's current free-plan limits before proceeding.
