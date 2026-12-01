# Hashrate Pool

**Bitcoin (SHA-256) mining pool** — [hashrate.online](https://hashrate.online)

- Pool fee: **2%**
- Minimum payout: **0.001 BTC**. Payouts go automatically to your own wallet.
- Register with your Bitcoin address (bc1q, bc1p, 3, 1) and protect the account with a TOTP authenticator app. No email sign-up.
- Earnings are credited once a day for the previous UTC day.
- No minimum hashrate, no country restriction.

## Stratum V1 endpoints

Port `3333` is recommended. Port `25` works as a fallback if 3333 is blocked.

| Region  | URL |
|---------|-----|
| Global  | `stratum+tcp://s7.hashrate.online:3333` |
| US      | `stratum+tcp://us.hashrate.online:3333` |
| Denmark | `stratum+tcp://dk.hashrate.online:3333` |
| France  | `stratum+tcp://fr.hashrate.online:3333` |
| UAE     | `stratum+tcp://ae.hashrate.online:3333` |
| India   | `stratum+tcp://in.hashrate.online:3333` |
| China   | `stratum+tcp://cn.hashrate.online:3333` |
| Japan   | `stratum+tcp://jp.hashrate.online:3333` |

Pick the closest region as Pool 1 and another region as Pool 2 for failover.

## Miner settings

| Field    | Value |
|----------|-------|
| Pool URL | `stratum+tcp://<region>.hashrate.online:3333` |
| Worker   | `YOUR_BTC_ADDRESS.rig1` |
| Password | `x` |

### Example: cgminer / bmminer config

```json
{
  "pools": [
    { "url": "stratum+tcp://us.hashrate.online:3333", "user": "YOUR_BTC_ADDRESS.rig1", "pass": "x" },
    { "url": "stratum+tcp://fr.hashrate.online:3333", "user": "YOUR_BTC_ADDRESS.rig1", "pass": "x" },
    { "url": "stratum+tcp://s7.hashrate.online:25",   "user": "YOUR_BTC_ADDRESS.rig1", "pass": "x" }
  ]
}
```

### Example: cpuminer / test connection

```bash
cpuminer -a sha256d -o stratum+tcp://s7.hashrate.online:3333 -u YOUR_BTC_ADDRESS.test -p x
```

## Links

- Docs and miner setup: https://hashrate.online/docs
- Payouts: https://hashrate.online/docs/withdrawals
- Calculator (estimates only): https://hashrate.online/calculator
- Troubleshooting: https://hashrate.online/docs/troubleshooting
- Guide: [How to Start Bitcoin Mining with Hashrate Pool](https://hashrateonline.blogspot.com/2026/12/how-to-start-bitcoin-mining-with.html)
- BitcoinTalk thread: https://bitcointalk.org/index.php?topic=5601452.0

---

Mining income depends on network difficulty, transaction fees and the BTC price. Nothing here is a promise of profit.
