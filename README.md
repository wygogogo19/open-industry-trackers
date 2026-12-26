# Open Industry Trackers (CC-BY-4.0)

Daily, automated SHA-256 change-detection snapshots of official vendor pricing, API specifications, and regulatory policy pages across e-commerce SaaS, Telegram/TON/MCP ecosystems, and China industry policy sources.

## Live Dashboards & Data Sources

| Dataset | Web Tracker | JSON / CSV | Source Site |
|---|---|---|---|
| **Ecommerce SaaS Pricing & Docs (22 vendor pages)** | https://mercistack.com/trackers/saas-pricing/ | [JSON](https://mercistack.com/trackers/saas-pricing.json) · [CSV](https://mercistack.com/trackers/saas-pricing.csv) | [MerciStack](https://mercistack.com/) |
| **Telegram / TON / MCP / EU DSA Policy (21 official pages)** | https://industryreporthub.org/trackers/telegram-policy/ | [JSON](https://industryreporthub.org/trackers/telegram-policy.json) · [CSV](https://industryreporthub.org/trackers/telegram-policy.csv) | [Industry Report Hub](https://industryreporthub.org/) |
| **China Industry Information Feed (CIIN-coded)** | https://chinaindustryinfo.org/ | [API Index](https://chinaindustryinfo.org/api/v1/index.json) · [llms.txt](https://chinaindustryinfo.org/llms.txt) | [China Industry Information](https://chinaindustryinfo.org/) |

## Files in This Repository

- `data/saas-pricing.json` / `data/saas-pricing.csv`
- `data/telegram-policy.json` / `data/telegram-policy.csv`
- `data/cii-index.json`

Updated automatically every day via GitHub Actions (`.github/workflows/sync.yml`).

## License

Licensed under **CC-BY-4.0** — please cite the corresponding live tracker URL when referencing or republishing.
