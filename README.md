# Cargo Rust Systems Crates CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `software-package-lists` catalog, covering **75,824 verified records** in the full dataset.

* **Full downloadable CSV dataset (75,824 rows):** [https://specstream.ai/data/software-package-lists/cargo-rust-crates-2026](https://specstream.ai/data/software-package-lists/cargo-rust-crates-2026)
* **Browse all software package lists datasets:** [https://specstream.ai/data/software-package-lists](https://specstream.ai/data/software-package-lists)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai](https://specstream.ai)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search cloud --json
```

## Schema

| Column | Description |
| --- | --- |
| `Name` | Structured field from the live SpecStream software package lists dataset |
| `Ecosystem` | Structured field from the live SpecStream software package lists dataset |
| `Category` | Structured field from the live SpecStream software package lists dataset |
| `Org / Scope` | Structured field from the live SpecStream software package lists dataset |
| `Year` | Structured field from the live SpecStream software package lists dataset |
| `Updated` | Structured field from the live SpecStream software package lists dataset |
| `Repository` | Structured field from the live SpecStream software package lists dataset |
| `Source` | Structured field from the live SpecStream software package lists dataset |

## License

* CLI code: MIT License
* 50 row open sample CSV: CC BY 4.0 (attribution to SpecStream at https://specstream.ai/data/software-package-lists)
