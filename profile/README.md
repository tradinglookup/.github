# TradingLookup

Independent read-only financial data directory maintained by Alexander Burnett and Sydney Stones. We publish dated, primary-source datasets on proprietary trading firms, retail CFD broker loss rates, crypto exchange regulatory status, economic release schedules, and global stock exchange trading hours.

Current open-data mirror release: `v2026.12.1` (December 2026, snapshot 2026-12-08, 124 files, 136,668 CSV rows, CC BY 4.0).

## Public Resources

| Resource | Endpoint or Repository | Purpose |
|---|---|---|
| Canonical Data Hub | https://tradinglookup.com/data/ | Download verified CC BY 4.0 CSV and JSON tables |
| Public Data Mirror | https://github.com/tradinglookup/data | Versioned CSV/JSON release snapshots with SHA-256 checksums |
| Read-Only MCP Server | https://tradinglookup.com/mcp | 19 read-only tools via unauthenticated Streamable HTTP for AI agents |
| Directory-Clean MCP | https://tradinglookup.com/mcp/directory | 18 read-only tools with zero promo codes or referral strings |
| OpenAPI 3.1 Spec | https://tradinglookup.com/openapi.json | Machine-readable schema for REST and GPT integrations |
| Academic Citations | https://tradinglookup.com/academic-citations/ | Live Zenodo DOIs, Harvard Dataverse DOI, BibTeX, and RIS |
| University Kit | https://tradinglookup.com/for-universities/ | Affiliate-free CC BY 4.0 teaching datasets and Colab starters |
| Embed Kit | https://tradinglookup.com/embed-kit/ | Free zero-JS SVG badges, charts, Atom feeds, and iCalendar |

## Research Highlights

- **Zero Paid Placements:** Rankings, cost-to-funded tables, and Fine Print Index scores cannot be bought.
- **Monte Carlo Pass Probability Study:** 44,400,000 simulated paths across 148 prop firms (rules as of 2026-11-25).
- **Archival DOIs:** Zenodo CFD Series (`10.5281/zenodo.23735499`), US Futures Prop Ledger (`10.5281/zenodo.24400023`), and Harvard Dataverse (`10.7910/DVN/MN9PYC`).

## Canonical Deep Hubs

- [US Futures Prop Firms](https://tradinglookup.com/prop-firms/us-futures/) — Verified evaluation fees, activation fees, drawdown rules, and Fine Print Index scores
- [Forex Prop Firms](https://tradinglookup.com/prop-firms/forex/) — Forex/CFD prop firm pricing, targets, loss limits, and restrictive-clause audits
- [Payout Rules](https://tradinglookup.com/prop-firms/payout-rules/) — Payout splits, minimum withdrawal thresholds, schedules, and consistency caps
- [Pass Probability Study](https://tradinglookup.com/prop-firms/pass-probability-study/) — 44.4M-path Monte Carlo pass and first-payout cost benchmarks across 148 firms
- [Prop Firm Side-by-Side Compare](https://tradinglookup.com/prop-firms/compare/) — Head-to-head fee, drawdown, consistency, and rule comparison without paid rankings
- [Prop Firm Calculators & Tools](https://tradinglookup.com/prop-firms/tools/) — Interactive lot size, drawdown, consistency, true cost, payout, and pass-probability calculators
- [Trading Journals Compared](https://tradinglookup.com/trading-tools/trading-journals/) — Broker compatibility, import methods, pricing, and feature comparison for trade journals

## Connect via MCP

```json
{
  "mcpServers": {
    "tradinglookup": {
      "url": "https://tradinglookup.com/mcp/directory"
    }
  }
}
```

## License and Risk Notice

Open datasets are published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). CFDs are complex instruments and come with a high risk of losing money rapidly due to leverage.

Data only, not financial advice. Verified by TradingLookup.
