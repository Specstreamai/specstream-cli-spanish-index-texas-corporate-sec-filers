# Spanish Index Texas Corporate SEC Filers CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Spanish US Corporate Registry v2 Directory** (1,711,687 total rows across Spanish localized US corporate entity registry lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Spanish Index Texas Corporate SEC Filers"
```

## Sample Schema

Columns: `entity_name`, `reg_id`, `reg_source`, `entity_structure`, `category`, `state_name`, `city`, `cohort_label`, `status`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/es-us-corporate-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
