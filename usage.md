# SentinelLite usage guide

This guide covers the scripts currently implemented in the repository: a synthetic access-log generator and a basic log parser.

## Requirements

- Python 3
- No third-party packages for the current scripts

## Setup

Clone the repository and move into its directory:

```bash
git clone https://github.com/HuzaifaMohammed00/SentinelLite.git
cd SentinelLite
```

Ensure the `data/` directory exists if it is not already present:

```bash
mkdir -p data
```

## Generate sample logs

```bash
python3 scr/log_generator.py
```

The script creates sample web access log data under `data/`.

## Parse and classify the sample logs

```bash
python3 scr/parser.py
```

The parser extracts fields from the sample log and reports requests matching its implemented detection patterns. The data and detections are intended for learning; they are not a production monitoring system.

## Current scope

SQLite persistence, threat-intelligence enrichment, and automated incident reports are not yet implemented. Check the [project README](README.md) for the current feature summary.

## Safety

Run this project locally with its synthetic sample data. Only test security tools or techniques on systems for which you have explicit authorization.
