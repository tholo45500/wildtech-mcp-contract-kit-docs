# Wildtech Studio — MCP Contract Kit

**Update MCP servers without unexpectedly breaking agents.**

This repository is the public documentation and demonstration for Wildtech Studio’s MCP Contract Kit 1.0.0. The customer software is distributed separately.

**Start here for free / Commencer gratuitement :** [Read the bilingual mission-recovery walkthrough](mission-recovery-demo.md) — actual synthetic run: lost response, ambiguous receipt, then seven unique records and two detected duplicates. [Download Connect + v5 demo](https://wildtechstudio.gumroad.com/l/qmtcce?utm_source=github&utm_medium=readme&utm_campaign=mission_recovery). Full reproduction additionally requires Replay and Checkpoint.

[Buy MCP Contract Kit on Gumroad](https://wildtechstudio.gumroad.com/l/sjsiee) · [Wildtech Studio showcase](https://wildtech-studio-preview.tholo45500.workers.dev/)

## What it does

- Capture tool definitions from a specifically trusted, local MCP stdio server.
- Compare two snapshots for potential contract regressions or changes that require human review.
- Generate deterministic JSON results, static HTML reports, and CI exit codes.
- Work locally without an AI service, subscription, telemetry, or runtime dependency.

**Qualified target:** Linux x86_64, Node.js 24, MCP stdio 2025-11-25 only. This is a declared subset of MCP/JSON Schema, not a general schema validator or security sandbox. Other operating systems and protocol versions have not been qualified.

CI exit codes: 0 compatible within the declared subset; 1 potential break; 2 human review; 3 error; 120 failed or partial output in the corrected edition. Block automatic promotion on any nonzero code or absent/incomplete output.

## Demo

The sample reports use synthetic tool definitions. Download/open the HTML locally in a browser. No real data, API key, account or network is required.

- [English example](demo-en.html) · [View live](https://wildtech-studio-preview.tholo45500.workers.dev/demo-en)
- [Exemple français](demo-fr.html) · [Voir en ligne](https://wildtech-studio-preview.tholo45500.workers.dev/demo-fr)

## Status

1.0.0 release candidate customer packaging passed 180 tests, strict TypeScript checking, offline installation and byte-identical reproducible builds. The creator’s Gumroad test purchase and download succeeded with no charge. Version 1.0.0 is now published on Gumroad. Base price €2.99 before applicable local tax. The final applicable total is displayed at checkout.

## Français

Le Kit compare deux captures de contrats d’outils MCP et signale les ruptures potentielles ou les cas exigeant une revue manuelle. Exécution locale, rapports JSON/HTML et CI. Périmètre : Linux x86_64, Node.js 24, protocole MCP stdio 2025-11-25. Aucun abonnement obligatoire. Les échantillons sont fictifs.

[Disponible sur Gumroad](https://wildtechstudio.gumroad.com/l/sjsiee) : 2,99 € HT, taxes applicables calculées au moment de la commande. Le montant total applicable est indiqué avant confirmation du paiement.

**Ce dépôt contient uniquement les documents et démonstrations. Ni moteur, ni archive client payante, ni données NEXUS ne sont inclus.**


## Wildtech Toolkit — native Rust updates

- [Connect](https://wildtechstudio.gumroad.com/l/qmtcce) — free local event adapter; native Rust edition available alongside the original Python edition and demonstration.
- [Mission Ledger](https://wildtechstudio.gumroad.com/l/kbtmni) — native Rust cost ledger available alongside the original Python edition (€2.99 before applicable tax).

- [Replay](https://wildtechstudio.gumroad.com/l/nkqctt) — native Rust offline log inspector, with hardened optional Python compatibility in the new ZIP (€2.99 before applicable tax).
- [Watchdog](https://wildtechstudio.gumroad.com/l/tlwuio) — native Rust mission monitor; for Python demos/tests use `python3 -IB`, never `-O` (€2.99 before applicable tax).

- [Checkpoint](https://wildtechstudio.gumroad.com/l/usllnk) — native Rust local recovery ledger, client v2 (€2.99 before applicable tax).
- [MCP Contract Kit](https://wildtechstudio.gumroad.com/l/sjsiee) — hybrid client v2, corrected Node.js default and optional native Rust. Optional native capture requires glibc ≥ 2.39 and exact local ICU 78.3 (not included); no untrusted executables.
- [Complete Pack](https://wildtechstudio.gumroad.com/l/eklkck) — all five paid tools plus free Connect (€9.99 before applicable tax). Toolkit Demo v5 is available with Connect.

The native Linux x86_64 builds were checked independently on synthetic fixtures, including output-failure handling and client extraction. For Ledger, Watchdog and Checkpoint, SQLite 3.46.1 was tested. The five native utilities require glibc ABI ≥ 2.34; the optional Contract Kit native executable requires ≥ 2.39. Individual internal evaluation license, not a production or universal compatibility qualification.

Les éditions Rust de Connect, Mission Ledger, Replay, Watchdog et Checkpoint sont disponibles, ainsi que Contract Kit hybride v2 (Node corrigé par défaut, Rust en option) et la démo v5. Les versions Python d’origine restent accessibles pendant la transition. Les tests indépendants ont porté sur des données fictives et un périmètre Linux x86_64 documenté ; aucune garantie de production. Utiliser les nouveaux ZIP, notamment Watchdog v3, Checkpoint v2, Contract Kit hybride v2 et la démo v5. Les anciennes archives sont historiques : ne pas exécuter l’ancienne distribution Node (erreur de sortie pouvant passer pour un succès).
