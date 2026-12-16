# SentinelLite

SentinelLite is a Python command-line learning project for generating sample web access logs and reviewing them for a small set of suspicious request patterns. It is designed to demonstrate introductory SOC-style log triage with synthetic data.

## Implemented

- Generate sample Apache/Nginx-style access log entries.
- Parse log entries to extract IP addresses, request paths, and HTTP status codes.
- Classify selected SQL injection and unauthorized-admin request patterns.
- Display detected events and unique source IP addresses.

The current implementation is a lightweight prototype. SQLite storage, external threat-intelligence lookups, and incident-report generation are future ideas, not implemented features.

## Requirements

- Python 3
- No third-party packages are required for the implemented scripts.

## Run

From the repository root:

```bash
python3 scr/log_generator.py
python3 scr/parser.py
```

The generator writes sample data under `data/`. See the [usage guide](usage.md) for more detail.

## Project layout

```text
SentinelLite/
├── data/                 # Sample access log data
├── scr/                  # Log generator and parser
├── README.md
└── usage.md
```

## Safety

The included data is synthetic and intended for local education. Do not use security tools or test payloads against systems without explicit authorization.

## Author

Huzaifa Mohammed
