# Wildtech Studio — MCP Contract Kit

**Update MCP servers without unexpectedly breaking agents.**

This repository is the public documentation and demonstration for Wildtech Studio’s MCP Contract Kit 1.0.0. The customer software is distributed separately.

## What it does

- Capture tool definitions from a specifically trusted, local MCP stdio server.
- Compare two snapshots for potential contract regressions or changes that require human review.
- Generate deterministic JSON results, static HTML reports, and CI exit codes.
- Work locally without an AI service, subscription, telemetry, or runtime dependency.

**Qualified target:** Linux x86_64, Node.js 24, MCP stdio 2025-11-25 only. This is a declared subset of MCP/JSON Schema, not a general schema validator or security sandbox. Other operating systems and protocol versions have not been qualified.

CI exit codes: 0 compatible within the declared subset; 1 potential break; 2 human review; 3 error. Block automatic promotion for both 1 and 2.

## Demo

The sample reports use synthetic tool definitions. Download/open the HTML locally in a browser. No real data, API key, account or network is required.

- [English example](demo-en.html)
- [Exemple français](demo-fr.html)

## Status

1.0.0 release candidate customer packaging passed 180 tests, strict TypeScript checking, offline installation and byte-identical reproducible builds. The creator’s Gumroad test purchase and download succeeded with no charge. Customer launch is being prepared; the product is not yet available to the public for purchase. The planned base price is €4.99 before applicable local tax (France test checkout: €5.99 total).

## Français

Le Kit compare deux captures de contrats d’outils MCP et signale les ruptures potentielles ou les cas exigeant une revue manuelle. Exécution locale, rapports JSON/HTML et CI. Périmètre : Linux x86_64, Node.js 24, protocole MCP stdio 2025-11-25. Aucun abonnement obligatoire. Les échantillons sont fictifs.

**Ce dépôt contient uniquement les documents et démonstrations. Ni moteur, ni archive client payante, ni données NEXUS ne sont inclus.**
