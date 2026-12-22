# Battery-Check

**An independent battery health test with a verifiable certificate, for used electric cars, using a low-cost Bluetooth OBD dongle and a smartphone.**

> Status: early development, closed beta in preparation. The source code is currently private; this repository describes the project. Access for reviewers is available on request.

---

## The problem

When you buy a used electric car, the most expensive part, the traction battery, is a black box. Its State of Health (SoH) decides range and resale value, but:

- manufacturer data is locked inside the car or the manufacturer's cloud,
- generic OBD apps show raw values that private buyers cannot interpret or trust,
- professional battery tests usually need an appointment or rented hardware and cost a three-digit euro amount.

The result: buyers guess, and honest sellers have no simple way to prove that a battery is in good shape.

## The idea

Battery-Check works like an internet speed test for EV batteries:

1. Plug an affordable Bluetooth Low Energy OBD dongle (e.g. vLinker MC+ or OBDLink CX) into the car.
2. Start the test in the app. It reads the battery data in a few minutes.
3. Get the result: State of Health in percent, a grade, and for supported models a **cryptographically signed certificate** with a **public verification page**. A buyer can check that the certificate is genuine and unchanged.

For cars that cannot be read via OBD, a cheaper "estimate" based on manufacturer cloud data is planned (clearly marked, without a certificate).

## How it works

```mermaid
flowchart LR
  Car[Car battery system] -- read-only diagnostic requests --> Dongle[BLE OBD dongle]
  Dongle <--> App[App<br/>iPhone / Android / Mac]
  App -- raw responses --> Server[Evaluation server]
  Server -- model profile decodes data,<br/>plausibility checks --> Result[SoH + grade]
  Result --> Cert[Signed certificate<br/>+ public verification page]
```

- **The app is a "dumb executor":** it only sends the diagnostic requests a model profile asks for and forwards the raw answers. All decoding happens on the server, so support for new car models can be added without an app update.
- **Model profiles:** one profile per car model describes which control unit to ask, what to ask for and how to convert the answer (for example energy content, cell voltages, odometer). Profiles are built from our own measurements and validated against a reference before a model can receive certificates.
- **Plausibility checks:** results outside physical limits (for example SoH outside 50 to 105 %, implausible cell voltages, or inconsistent pack voltage) never produce a certificate.
- **Signed certificates:** certificates are signed with Ed25519. The public verification page shows whether a certificate is genuine.

## Safety and privacy by design

- **Strictly read-only.** The app can never write to a vehicle. Every request passes a lock before it is sent: only reading diagnostic services are allowed, only whitelisted adapter commands, and only diagnostic addresses. This is covered by automated tests.
- **No personal data in code or logs.** Vehicle identification numbers are masked in every report and never stored in the code base.
- **Beta recordings only with consent.** Beta testers can record anonymized raw data of their car to help add new models, only after explicit consent.

## Current status

| Part | Content | Status |
|---|---|---|
| 1 | Evaluation server: profiles, plausibility checks, signed certificates, verification page | done |
| 2 | App with read-only OBD layer and beta recording mode | done |
| 3 | First real car profiles from our own test cars (starting with VW e-Golf 35.8 kWh) | in progress |
| 4 | Payment and app integrity checks | planned |
| 5 | Manufacturer cloud estimate | planned |
| 6 | Beta program, privacy and legal texts | planned |

- Around 300 automated tests (server and app).
- The app runs today on macOS as a development build, end to end against the real evaluation server with a simulated car. iPhone and Android follow.
- Test cars available for the first profiles: Renault Zoe, VW e-Golf, Ford Explorer EV, Citroën ë-C4.

## Built with Claude Code

The project is built by a single founder who is not a professional developer, together with Claude Code: written plans, test-first development, independent code reviews of every stage, and a written record of every technical decision.

## Screenshots

Start screen of the current development build on macOS (the app is in German for now):

<img src="screenshots/start.png" alt="Battery-Check start screen with the button 'Batterie prüfen' (check battery) and a three-step guide" width="600">

## Contact

Questions or interest in the beta? Please open an issue in this repository.

---

© 2026 Battery-Check. All rights reserved. This repository contains only a project description; no source code is published here.
