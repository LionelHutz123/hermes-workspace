# Hermes Workspace

Persistent workspace for Hermes Agent -- plans, docs, analysis, and artifacts that live outside the [trading-screener-platform](https://github.com/LionelHutz123/trading-screener-platform) repo.

## Structure

```
hermes-workspace/
├── docs/
│   ├── plans/          # Implementation plans, roadmaps
│   ├── research/       # Research notes, findings
│   ├── analysis/       # Data analysis reports
│   └── reference/      # Reference material, cheatsheets
├── artifacts/
│   ├── diagrams/       # Architecture diagrams, flowcharts
│   └── data-exports/   # Exported data snapshots
├── notes/              # General notes, session logs
├── scripts/            # Utility scripts
└── README.md
```

## Purpose

- Durable storage for non-code artifacts
- Version-controlled documentation
- Cross-session continuity for Hermes Agent
- Clean separation from the trading platform codebase
