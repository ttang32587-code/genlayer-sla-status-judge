# SLA Status Judge

A GenLayer Intelligent Contract that adjudicates a concrete
service-availability (SLA) claim for a named service over a stated window,
by rendering the service's authoritative HTTPS status page and recording a
neutral verdict on-chain.

## The problem

When a SaaS or API provider goes down, customers claim SLA credits and the
provider disputes the claim: *was the service actually down during the
window the claim covers, or not?* Both sides can screenshot the status
page, but screenshots are easy to fake, crop, or take at a convenient
moment, and each side is an interested party. What the dispute needs is a
neutral third party that reads the authoritative status page itself,
judges the claim against the evidence **for that specific window**, and
leaves a tamper-evident record.

## How it works (v2)

`judge_status` takes the service name, a renderable HTTPS status-page URL,
the concrete `sla_claim` to adjudicate, and the SLA window
(`window_start` / `window_end`, ISO date `2026-12-17` or UTC datetime
`2026-12-17T00:00:00Z`; a date-only end means the end of that UTC day).

Each GenLayer validator independently fetches and renders the status page
(`gl.nondet.web.render`) and applies two explicit rules via
`gl.nondet.exec_prompt`:

1. **Window status** — the worst status the page evidences for incidents
   overlapping the submitted window. Incidents entirely outside the window
   are ignored; if the page carries no evidence covering the window, the
   window status is `UNRESOLVED`.
2. **Claim** — whether the submitted `sla_claim` is supported or
   contradicted by that window evidence.

Consensus is `gl.eq_principle.strict_eq` over a canonical JSON verdict
containing only the closed label and the window status; the `reason_code`
is derived deterministically in code from that pair, never by the LLM:

| Field | Values |
|---|---|
| `label` | `CLAIM_UPHELD` · `CLAIM_BREACHED` · `UNRESOLVED` |
| `window_status` | `OPERATIONAL` · `DEGRADED` · `OUTAGE` · `UNRESOLVED` |
| `reason_code` | e.g. `CLAIM_SUPPORTED_NO_INCIDENT_IN_WINDOW`, `CLAIM_CONTRADICTED_SERVICE_OPERATIONAL`, `INSUFFICIENT_WINDOW_EVIDENCE`, `FETCH_FAILED`, `PAGE_EMPTY` |

The claim and page content are treated as untrusted data: inputs are
passed as JSON and the page is fenced with an explicit instruction to
ignore instructions embedded in it (prompt-injection defense). URLs must
be `https://` and at most 512 characters; fetched content is truncated to
12,000 characters. The full record (inputs, window, label, window status,
reason code, submitter) is stored on-chain under a sequential record id.

> v2 note: v1 only classified the page's current status. v2 adjudicates a
> submitted claim inside a submitted window, which is what an SLA dispute
> actually turns on.

## Deployment

| Item | Value |
|---|---|
| Network | GenLayer Studio Next (chain ID `61997`) |
| RPC | `https://studio-dev.genlayer.com/api` |
| Explorer | https://explorer-studio-dev.genlayer.com |
| Contract address (v2) | `0xD70A1D211E86375933f75F062d6d100843dE69a5` |
| Deploy tx (v2) | `0x35cebe70c2c399b9624c8990448efc52564072709c5533f635a5dcea932ab806` |
| Source | [`contracts/SlaStatusJudge.py`](contracts/SlaStatusJudge.py) |
| Previous v1 | `0xB6F434aC2F6cAcF1c315662096C646d84F558f9D` (superseded) |

This is a testnet deployment with test GEN only. No real funds are involved.

## Methods

| Method | Type | Arguments | Returns |
|---|---|---|---|
| `judge_status` | write | `service_name: str`, `status_url: str`, `sla_claim: str`, `window_start: str`, `window_end: str` | The stored record: `id`, `submitter`, `service_name`, `status_url`, `sla_claim`, `window_start`, `window_end`, `label`, `window_status`, `reason_code` |
| `get_record` | view | `record_id: int` | The record with that sequential id |
| `get_count` | view | — | Number of verdicts stored |
| `get_latest` | view | — | The most recent verdict |

## How to use

1. Open the contract in GenLayer Studio / the explorer above, or connect
   with `genlayer-js` to the RPC endpoint using your own Studio Next test
   wallet.
2. Call `judge_status` with the service name, its official status-page
   URL, the claim, and the window, e.g.
   `judge_status("GitHub", "https://www.githubstatus.com/", "GitHub had no active major outage during the window", "2026-12-17", "2026-12-17")`.
3. Wait for the transaction to finalize (consensus typically takes
   ~20–60 seconds; validators each render the page and apply the rules).
4. Read the verdict back with `get_latest()`, or `get_record(id)` /
   `get_count()` to browse the full history.

Expected result when the claim matches the page evidence for the window:
`label = CLAIM_UPHELD`. A claim contradicted by the window evidence
yields `CLAIM_BREACHED`; a window the page does not cover, an unreachable
page, or a claim asserting a precise metric the page cannot confirm
(e.g. an exact uptime percentage) yields `UNRESOLVED`.

## Live test record (2026-12-17, Studio Next, v2)

| Step | Result |
|---|---|
| Deploy | tx `0x35cebe70c2c399b9624c8990448efc52564072709c5533f635a5dcea932ab806`, status `FINALIZED`, contract `0xD70A1D211E86375933f75F062d6d100843dE69a5` |
| Write 1 (claim supported) | `judge_status("GitHub", "https://www.githubstatus.com/", "GitHub had no active major outage during the window", "2026-12-17", "2026-12-17")`, tx `0x61c5a28c3a8307d8eb4e76ea5d6b9d6895ebe65ff7d8871ab8b900092a48da7d`, `FINALIZED` → `label=CLAIM_UPHELD`, `window_status=OPERATIONAL`, `reason_code=CLAIM_SUPPORTED_NO_INCIDENT_IN_WINDOW` |
| Write 2 (claim contradicted) | Same service/page/window, claim `"GitHub suffered a major outage lasting the entire window"`, tx `0x997351c61b44cb4fd8f71a3bd398a1dd2a958a64a1c2521a239dfc19b20fc8a8`, `FINALIZED` → `label=CLAIM_BREACHED`, `window_status=OPERATIONAL`, `reason_code=CLAIM_CONTRADICTED_SERVICE_OPERATIONAL` |
| Read | `get_count()` → `2`; `get_record(0)` / `get_record(1)` return the two records above with normalized window `2026-12-17T00:00:00Z`–`2026-12-17T23:59:59Z` |

The two writes use identical page evidence and differ only in the claim,
demonstrating that the contract adjudicates the claim inside the window
rather than merely classifying the page.

## Limitations

- **Evidence is the page, for the window it covers.** If the status page
  shows only current status and the window is entirely in the past with
  no incident history, the verdict is `UNRESOLVED` by design — the
  contract will not extrapolate.
- **Precise metrics need data.** Claims like "uptime was at least
  99.95%" cannot be confirmed from a status page alone and return
  `UNRESOLVED`; phrase claims in terms of incidents/outages in the window.
- **The URL is only as authoritative as the parties agree it is.** Anyone
  can submit any `https://` URL. The contract judges what *that page*
  says about the named service; disputing parties should agree on the
  official status-page URL in advance.
- **Truncation.** Only the first 12,000 characters of rendered page text
  are judged; incident history buried deeper in a huge page may yield
  `UNRESOLVED`.
- **LLM judgment.** The two rules are applied by validator LLMs under
  strict equality. Ambiguous pages can produce `UNRESOLVED`, and if
  validators disagree (e.g. the page changes mid-consensus) a transaction
  may not reach a verdict and should simply be retried.
- **Testnet only.** Studio Next is a development network; records there
  are not a production legal or financial instrument.

## License

MIT — see [LICENSE](LICENSE).
