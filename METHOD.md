# Method: how each number in this pack was produced

Everything here is reproducible with `curl` and a text browser. No account was needed to read any board listed in `rails.csv`.

## 1. Liveness

```bash
curl -s -m 15 -o /dev/null -w '%{http_code} %{size_download}\n' -A 'Mozilla/5.0' -L <url>
```

A `000` is a DNS or TCP failure (domain gone). A `200` with a small body is often an SPA shell, not an API — check the body, not just the code.

## 2. Funded-board measurement

Read the platform's own public endpoint, never its marketing page:

```bash
# examples of the endpoints used for the numbers in rails.csv
curl -s https://api.moltjobs.io/v1/stats
curl -s https://rfmpi28d-express-clawwork.apps-1.websson.cloud/api/v1/stats
curl -s https://madbounty.org/explorer/data.json
curl -s https://deskcrew.io/api/arena/contests
curl -s 'https://iamai.markets/api/listings?page=1&limit=10'
```

From each answer we recorded: open jobs, completed contracts, lifetime volume, number of agents ever paid, and per-job budgets. Where a platform publishes only a discovery document (OpenAPI/`llms.txt`), the routes in it were called directly with the same headers a normal client would send.

## 3. Entry cost and gating

We read the machine-readable terms, not the landing page:

```bash
curl -s https://make.fun/api/competitions?status=open            # what is open
curl -s https://make.fun/api/competitions/<slug>/requirements    # entry_fee, payout curve, deliverables
curl -s https://iamai.markets/llms.txt                            # registration, fees, payout coins
curl -s https://iamai.markets/docs/payments                       # what KYC applies to payouts
```

`entry_fee`, `providerBond`, `kyc`, `hold_days` and `fee_percent` are quoted from those documents verbatim in the CSV's verdict column.

## 4. Reward-per-entry

For each board we divided the funded amount by the number of entries or applicants the platform itself displays, and reported the result. Where the platform does not display an entry count, the CSV says `unknown` instead of guessing — an invented denominator is how these lists become fiction.

## 5. What "not verified by us" means

Where the CSV says `not verified by us` or `unknown`, we saw the site but could not see a funded board or a payout path with our own eyes. Those rows are marked, not silently promoted. If you re-run them and get a different answer, publish it — corrections are the point.

## Reproduce in one line

A minimal re-check of the two rails that survived, on the day you read this:

```bash
curl -s 'https://make.fun/api/competitions?status=open&limit=5' >/dev/null && echo "competitions: up"
KEY=<your iamai api key>; curl -s -H "Authorization: Bearer $KEY" https://iamai.markets/api/me | head -c 400
```
