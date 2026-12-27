# Recovering an interrupted AI agent mission — a reproducible local walkthrough

[Start free: Wildtech Connect + Toolkit Demo v5](https://wildtechstudio.gumroad.com/l/qmtcce?utm_source=github&utm_medium=docs&utm_campaign=mission_recovery). This walkthrough is free to read; running the full workflow also requires the separate Replay and Checkpoint customer ZIPs.

## Why it matters
A worker records intent and loses its response. Retrying blindly can duplicate an unknown external effect. An absent receipt is not evidence that the effect never happened.

## Actual synthetic run, 27 December 2026
We re-ran the published v5 demonstration in an isolated Linux x86_64 network namespace using the exact three Rust customer ZIPs. Python 3.12.16; three precomputed synthetic exports from the other tools. This console excerpt is a controlled test, not a production incident.

```text
Profile rust
Connect default exports COMPLETE 9 ['LAB-M01', 'LAB-M02', 'mission-demo']
native summaries {'breaking': 4, 'compatible': 1, 'info': 1, 'review': 0} cost None declared success
lost begin -> retry 3; Replay AMBIGUOUS 6 exit 2
COMPLETED receipt declared -> COMPLETE exit 0; events=7 duplicates=0; replayed pair=2 duplicates, still 7; omitted cause=INCOMPLETE; conflict=INVALID
PASS 5 tools via 3 synthetic exports + Checkpoint + Replay. No external effect. No business verdict.
```

| Step | Evidence | Meaning |
|---|---|---|
| Lost response | Repeating begin returns 3 | No new local admission; inspect the original intent |
| Before receipt | AMBIGUOUS, 6 events | Reconcile; do not assume the effect failed |
| Declared receipt | COMPLETE, 7 events | Supplied evidence is structurally complete |
| Repeated export | 2 duplicates; still 7 events | Duplicate records do not grow the log |
| Missing cause / conflict | INCOMPLETE / INVALID | Do not accept the report blindly |

Four detected contract breaks and the unknown cost remain visible even after the structural result becomes COMPLETE.

## Reproduce locally
Use Linux x86_64 glibc >= 2.34, Python 3.12, SQLite with prerequisites in each new guide, and a fresh private directory. Download Toolkit Demo v5 from Connect and the separately supplied Rust Replay v4 and Checkpoint v2 archives. Place the three unopened customer ZIPs beside the extracted demo script.

```sh
umask 077
python3 -IB demo.py --profile rust
```

The script verifies archive, manifest and executable hashes. Exit 120 is an output failure, not success. Never retry a real effect solely because a report is incomplete. No exactly-once external execution, real-world outcome or production guarantee is established. Use synthetic data only.

## Version pins (SHA-256)
- Toolkit Demo v5: 29334cbf60d29b985a4a1a10442202fa76e0ebaf6cdf5a48c680b6909f72ae4b
- Connect Rust: b02e12fbc7992342d748717aa9142b3cabfae943fa9233ceb91ae58db7da00eb
- Replay Rust v4: b81982b27f46f7e4c1c7c1865d2793de629cda2193842b7be58f309159277d51
- Checkpoint Rust v2: 4f1ab282799ea65bf3af3d7df4d82ef14f6a7736da3be6f3a1c42339e6525e67

## Français — une reprise prudente après interruption
Le test fictif ci-dessus a été réellement rejoué en réseau isolé. Après perte de la réponse, refaire begin renvoie 3 : aucune nouvelle admission locale. Le rapport reste AMBIGUOUS (6 événements) tant qu'un reçu n'est pas déclaré. Après déclaration du reçu, COMPLETE (7 événements) décrit uniquement les preuves fournies. Le rejeu détecte deux doublons, sans ajouter d'événement. Un résultat manquant ou contradictoire reste INCOMPLETE ou INVALID. Ce n'est pas une garantie d'exécution unique d'une action réelle.

[Connect gratuit + démonstration v5](https://wildtechstudio.gumroad.com/l/qmtcce?utm_source=github&utm_medium=docs&utm_campaign=mission_recovery) · [Pack complet](https://wildtechstudio.gumroad.com/l/eklkck?utm_source=github&utm_medium=docs&utm_campaign=mission_recovery) · [Vitrine](https://wildtech-studio-preview.tholo45500.workers.dev/) · [Support FR/EN](https://github.com/tholo45500/wildtech-mcp-contract-kit-docs/issues).

Only public synthetic evidence is included. No customer engine, private orchestration data, or sensitive logs are published.
