# Mevent CLI
Node 22+ command-line client for local mevent-api. Start the API separately.

node src/cli.mjs health
node src/cli.mjs reconcile fixtures/gap.json

Exit codes: 0 success/consistent; 2 discrepancy; 1 error. MEVENT_API_URL may specify an operator-controlled HTTP(S) endpoint. No chain verification.
