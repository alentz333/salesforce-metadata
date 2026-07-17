# Salesforce Metadata & Flow Documentation

A collection of Salesforce metadata exports and accompanying documentation, demonstrating declarative automation (Flows) and metadata-driven development practices.

## Contents

- **`flow-export/`** — An SFDX-format project containing Salesforce metadata (Flows and supporting config), structured for source-driven deployment.
- **`flow-doc.md`** — Detailed technical documentation for the *"Set Active Customer on Account Creation"* Record-Triggered Flow, including trigger conditions, logic, and design rationale.

## Highlighted Flow

**Set Active Customer on Account Creation** — a Record-Triggered (AutoLaunched) Flow that automatically sets customer priority for US-based accounts on creation. See [`flow-doc.md`](./flow-doc.md) for full documentation.

## About

Metadata was exported from a personal Salesforce Developer Edition org (`alexlentz-dev-ed`). No production or customer data is included. This repository serves as a portfolio example of Salesforce administration, Flow design, and metadata documentation.

## Working with the SFDX Project

```bash
cd flow-export
sf project deploy start   # deploy metadata to a scratch/dev org (Salesforce CLI required)
```

## License

Personal project — all rights reserved.
