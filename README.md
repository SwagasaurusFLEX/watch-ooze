# watch-ooze

Live readout of a Solana cluster's validator set. Lives at <https://watch.ooze.run>. Watches mainnet by default.

## What it does

A FastAPI app that reads the cluster over RPC and serves JSON to the page:

- `/api/network`: slot, epoch progress, TPS and slots per second
- `/api/validators`: every vote account (`getVoteAccounts`): identity, stake, commission, last vote, credits, status
- `/api/validator/{vote_account}`: detail view: stake rank, vote lag, credit history, skip rate, next leader slot,
  and the validator's most recent produced block

The network and validator answers are cached for `CACHE_SECS` and shared by all visitors, so the RPC load stays flat
however many people watch. The RPC URL is never sent to the browser.

Read-only. No keys, no signing, no writes.

## Run locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload
```

## Environment variables

| var           | default                                        | notes                                              |
| ------------- | ---------------------------------------------- | -------------------------------------------------- |
| `RPC_URL`     | `https://api.mainnet-beta.solana.com`          | public endpoint is rate-limited; a keyed one (e.g. Helius) is better for steady traffic |
| `CLUSTER`     | `mainnet`                                      | the name shown on the page                         |
| `MY_IDENTITY` | `84zEgKV9w9B2C5h3Ahx61iZTRzU3wVrxJeBYmM9i1ggz` | this validator is pinned to the top, tagged OOZE  |
| `CACHE_SECS`  | `8`                                            |                                                    |
| `PORT`        | `8000`                                         |                                                    |

Back to the Alpenglow testnet: `RPC_URL=http://rpc.ooze.run:8899 CLUSTER=alpenglow`.
