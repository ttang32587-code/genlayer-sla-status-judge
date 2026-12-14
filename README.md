# SLA Status Judge

A GenLayer Intelligent Contract that adjudicates service-availability (SLA)
disputes by reading the service's authoritative status page and recording a
neutral verdict on-chain.

## The problem

When a SaaS or API provider goes down, customers claim SLA credits and the
provider disputes the claim: *was the service actually down, degraded, or
fine?* Both sides can screenshot the status page, but screenshots are easy to
fake, crop, or take at a convenient moment, and each side is an interested
party. What the dispute needs is a neutral third party that reads the
authoritative status page itself and leaves a tamper-evident, timestamped
record of what it said.

## Why GenLayer

A normal smart contract cannot fetch a web page or interpret its natural
language ("All Systems Operational", "degraded performance", "major outage").
GenLayer validators can: each validator independently fetches the status page
(`gl.nondet.web.render`) and runs an LLM classification
(`gl.nondet.exec_prompt`), and consensus is reached with
`gl.eq_principle.strict_eq` over a canonical JSON verdict containing only a
closed label plus a short reason code:

| Label | Meaning |
|---|---|
| `OPERATIONAL` | The page shows the service operating normally, no active incident. |
| `DEGRADED` | Partial degradation / minor incident; the service remains usable. |
| `OUTAGE` | Major outage; the service is down or unavailable. |
| `UNRESOLVED` | The page lacks enough evidence to decide (missing service, ambiguous, error/login page, fetch failure). |

The page content is fenced as untrusted data in the prompt, with an explicit
instruction to ignore any instructions embedded in it (prompt-injection
defense). URLs must be `https://` and at most 512 characters; fetched content
is truncated to 12,000 characters. The verdict, submitter, service name, and
URL are stored on-chain under a sequential record id.

## Deployment

| Item | Value |
|---|---|
| Network | GenLayer Studio Next (chain ID `61997`) |
| RPC | `https://studio-dev.genlayer.com/api` |
| Explorer | https://explorer-studio-dev.genlayer.com |
| Contract address | `0xB6F434aC2F6cAcF1c315662096C646d84F558f9D` |
| Deploy tx | `0x098c05d1f09063395a4890c36f1063ab54314eb8bc46ac2d238bd7f953c49061` |
| Source | [`contracts/SlaStatusJudge.py`](contracts/SlaStatusJudge.py) |

This is a testnet deployment with test GEN only. No real funds are involved.

## Methods

| Method | Type | Arguments | Returns |
|---|---|---|---|
| `judge_status` | write | `service_name: str`, `status_url: str` | The stored record: `id`, `submitter`, `service_name`, `status_url`, `label`, `reason_code` |
| `get_record` | view | `record_id: int` | The record with that sequential id |
| `get_count` | view | — | Number of verdicts stored |
| `get_latest` | view | — | The most recent verdict |

## How to use

1. Open the contract in GenLayer Studio / the explorer above, or connect with
   `genlayer-js` to the RPC endpoint using your own Studio Next test wallet.
2. Call `judge_status` with the service name and its official status-page URL,
   e.g. `judge_status("GitHub", "https://www.githubstatus.com/")`.
3. Wait for the transaction to finalize (consensus typically takes
   ~20–60 seconds; validators each fetch the page and classify it).
4. Read the verdict back with `get_latest()`, or `get_record(id)` /
   `get_count()` to browse the full history.

Expected result for a healthy service: a stored record whose `label` is
`OPERATIONAL` and `reason_code` is `STATUS_OPERATIONAL`. A status page
reporting a partial incident should yield `DEGRADED`, a full outage `OUTAGE`,
and an irrelevant or unreachable page `UNRESOLVED`.

## Live test record (2026-12-14, Studio Next)

| Step | Result |
|---|---|
| Deploy | tx `0x098c05d1f09063395a4890c36f1063ab54314eb8bc46ac2d238bd7f953c49061`, status `FINALIZED`, contract `0xB6F434aC2F6cAcF1c315662096C646d84F558f9D` |
| Write | `judge_status("GitHub", "https://www.githubstatus.com/")`, tx `0xeb35dcba9ae36e95e2de7888d67bf7d4a0b6919f0e680b4650a420b4c68b5bb9`, status `FINALIZED` |
| Read | `get_count()` → `1`; `get_record(0)` → `{"id": 0, "label": "OPERATIONAL", "reason_code": "STATUS_OPERATIONAL", "service_name": "GitHub", "status_url": "https://www.githubstatus.com/", "submitter": "0x7F129eCdf9C64E535edb019Bdfb4b01b83acbc48"}` |

## Limitations

- **Snapshot, not monitoring.** A verdict reflects the status page at the
  moment of the call. It does not measure uptime over a billing period; SLA
  credit math still needs the parties' agreed measurement window.
- **The URL is only as authoritative as the parties agree it is.** Anyone can
  submit any `https://` URL. The contract judges what *that page* says about
  the named service; it does not verify that the page is the provider's
  official status page. Disputing parties should agree on the URL in advance.
- **Truncation.** Only the first 12,000 characters of rendered page text are
  judged; a status buried deeper in a huge page may yield `UNRESOLVED`.
- **LLM judgment.** Classification is done by validator LLMs under strict
  equality. Ambiguous pages can produce `UNRESOLVED`, and if validators
  disagree (e.g. the page changes mid-consensus) a transaction may not reach
  a verdict and should simply be retried.
- **Testnet only.** Studio Next is a development network; records there are
  not a production legal or financial instrument.

## License

MIT — see [LICENSE](LICENSE).
