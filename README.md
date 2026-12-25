# Wildtech Studio — MCP Contract Kit

**Update MCP servers without unexpectedly breaking agents.**

This repository is the public documentation and demonstration for Wildtech Studio’s MCP Contract Kit 1.0.0. The customer software is distributed separately.

[Buy MCP Contract Kit on Gumroad](https://wildtechstudio.gumroad.com/l/sjsiee) · [Wildtech Studio showcase](https://wildtech-studio-preview.tholo45500.workers.dev/)

## What it does

- Capture tool definitions from a specifically trusted, local MCP stdio server.
- Compare two snapshots for potential contract regressions or changes that require human review.
- Generate deterministic JSON results, static HTML reports, and CI exit codes.
- Work locally without an AI service, subscription, telemetry, or runtime dependency.

**Qualified target:** Linux x86_64, Node.js 24, MCP stdio 2025-11-25 only. This is a declared subset of MCP/JSON Schema, not a general schema validator or security sandbox. Other operating systems and protocol versions have not been qualified.

CI exit codes: 0 compatible within the declared subset; 1 potential break; 2 human review; 3 error. Block automatic promotion for both 1 and 2.

## Demo

The sample reports use synthetic tool definitions. Download/open the HTML locally in a browser. No real data, API key, account or network is required.

- [English example](demo-en.html) · [View live](https://wildtech-studio-preview.tholo45500.workers.dev/demo-en)
- [Exemple français](demo-fr.html) · [Voir en ligne](https://wildtech-studio-preview.tholo45500.workers.dev/demo-fr)

## Status

1.0.0 release candidate customer packaging passed 180 tests, strict TypeScript checking, offline installation and byte-identical reproducible builds. The creator’s Gumroad test purchase and download succeeded with no charge. Version 1.0.0 is now published on Gumroad. Base price €4.99 before applicable local tax (France test checkout: €5.99 total). The final applicable total is displayed at checkout.

## Français

Le Kit compare deux captures de contrats d’outils MCP et signale les ruptures potentielles ou les cas exigeant une revue manuelle. Exécution locale, rapports JSON/HTML et CI. Périmètre : Linux x86_64, Node.js 24, protocole MCP stdio 2025-11-25. Aucun abonnement obligatoire. Les échantillons sont fictifs.

[Disponible sur Gumroad](https://wildtechstudio.gumroad.com/l/sjsiee) : 4,99 € HT, 5,99 € TTC en France dans le panier testé. Le montant total applicable est indiqué avant confirmation du paiement.

**Ce dépôt contient uniquement les documents et démonstrations. Ni moteur, ni archive client payante, ni données NEXUS ne sont inclus.**
