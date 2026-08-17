# SPHERE — Pilot Edition

**SPHERE** is a macOS desktop app for generating and evaluating privacy-preserving
synthetic tabular data. It runs entirely on your Mac — your data never leaves your
machine.

This repository distributes the **Pilot Edition**, which is unlocked with an
organisation licence key issued under a pilot agreement. It is the same
application as the standard edition; only the way it is unlocked differs.

| | Standard edition | **Pilot edition** (this repo) |
|---|---|---|
| Unlocked by | An individual SPHERE account | **An organisation licence key** |
| Individual sign-up | Required, per person | **Not required** |
| Suited to | Individual researchers | **Teams under a pilot or site agreement** |
| Updates | [statzihuai/SPHERE](https://github.com/statzihuai/SPHERE) | This repository |

> Install **one** edition. The two are separate applications with separate update
> channels, and each will only ever update itself.

---

## Download

Get the latest build from the [Releases](https://github.com/statzihuai/SPHERE-pilot/releases) page.

## Requirements

- macOS 12 (Monterey) or later
- Apple Silicon (M1 / M2 / M3 / M4)
- A SPHERE **licence key** — issued with your pilot agreement
- Optional: an API key for the AI analyst, available at [sphereworld.ai](https://sphereworld.ai)

## Installation

1. Download `SPHERE-Pilot-0.2.3-arm64.dmg` from the [latest release](https://github.com/statzihuai/SPHERE-pilot/releases/latest)
2. Open the DMG and drag **SPHERE Pilot** into your Applications folder
3. Launch it and enter your licence key when prompted

The key is verified once at activation and re-checked periodically while the app
is running. The status is shown in the app header, where you can also release the
key from that machine.

---

## About the licence key

- **One key covers your organisation** — issue it to every user on the pilot; no
  individual accounts are created.
- **Keys are time-limited.** A key carries an expiry set by your agreement.
- **Keys can be updated or revoked remotely.** If a key is revoked or lapses, the
  app locks on its next check and stops running analyses. Nothing is deleted, and
  a renewed key restores access immediately.
- **A network connection is needed for the periodic re-check**, not for your
  analysis. Generation and evaluation run locally.

To extend, renew, or add seats to a key, contact
[zihuai@stanford.edu](mailto:zihuai@stanford.edu).

---

## What it does

- **Synthetic data generation** — produce privacy-preserving synthetic versions of
  your tabular CSV datasets, locally.
- **Fidelity evaluation** — compare means, variances, correlation structure, and
  marginal distributions between the real and synthetic data, scored 0–100.
- **Privacy risk assessment** — measure singling-out, linkability, and inference
  risk, normalised against a baseline so scores compare across datasets.
- **AI analyst** — ask questions in natural language; the assistant writes and runs
  the analysis code for you.
- **Sharing** — publish synthetic datasets with their evaluation certificate. Your
  real data never passes through SPHERE's servers.

### The two scores

| Score | What it measures |
|---|---|
| **Fidelity** | How closely the synthetic data reproduces the statistical properties of the real data — means, variances, correlations, and marginal distributions — on a 0–100 scale |
| **Privacy** | How resistant the synthetic data is to singling-out, linkability, and inference attacks, normalised against a baseline so that 100 means no measurable excess risk |

---

## Documentation

The full handbook is published with the standard edition and applies here
unchanged: [SPHERE Handbook](https://github.com/statzihuai/SPHERE/blob/main/HANDBOOK.md).

## Support

Questions, keys, and pilot logistics: [zihuai@stanford.edu](mailto:zihuai@stanford.edu)

---

© Zihuai He, Stanford University. Distributed under a pilot agreement; see the
terms accompanying your licence.
