# Operator Console — Source Integration and Security Review

**Source platform:** [Google AI Studio app](https://ai.studio/apps/c731359a-b96d-42d8-95e7-16b2f1f88859)  
**Project ID:** `c731359a-b96d-42d8-95e7-16b2f1f88859`  
**Source bundle:** `mcb-test-system-—-iec-60898-1_2015-operator-console (2).zip`  
**Review type:** Source inspection and dashboard-video comparison  
**Build/test status:** Not executed successfully; see Section 5.

## 1. Source package summary

The ZIP contains a React 19 / TypeScript front end, Vite 8 configuration, Tailwind CSS 4, an Express 4 server, domain/simulation functions, demonstration datasets, voice/audio support and a `node:test` suite with 16 test cases.

The visible application modules include Dashboard, Test Setup, Test Profiles, Pre-Test Safety, Live Test, Waveform Analysis, Results & Analysis, History & Reports, Diagnostics, Settings & Users, Alarm/Fault Center and voice support.

The source export is associated with the AI Studio project ID above. The AI Studio app URL itself was not accessible to the external page reader during this review; the project ID was confirmed from the uploaded source ZIP's `.aistudio/artifacts/brain/` directory.

## 2. Demonstration-mode boundary

The supplied recording shows this banner:

```text
SIMULATION RIG-01 · 18.0 V AC LOW-ENERGY MODE
40.000 kS/s V/I DMA CAPTURE
NOT FOR IEC COMPLIANCE VERDICT
```

The source initializes the virtual rig with `simulationMode: true`. The Express server advances a virtual frame sequence/timestamp at 20 Hz. The application includes generated waveform and seeded sample data.

No verified physical STM32 serial/USB/CDC, GPIO, ADC or DMA hardware-driver implementation was identified in the supplied client/server API paths. The UI's 40 kS/s label and simulated waveforms therefore must not be treated as proof of physical ADC/DMA acquisition.

**The console is a low-energy simulation/demo HMI in the supplied source state. It does not establish 10 kA output, an IEC 60898-1 compliance verdict, accredited laboratory capability or validated measurement accuracy.**

## 3. Critical findings before network or hardware deployment

### CR-01 — Front-end sign-in is not authentication

`src/App.tsx` pre-fills `ikhan` / `engineer123`. Its submit handler only rejects the literal password `wrong`; any other non-empty password changes local UI state to signed-in. It does not call `/api/auth/login`. This is a demo screen gate, not authentication or role enforcement.

### CR-02 — Hard-coded backend seed-password fallback

`server.ts:getSeedDemoPassword()` falls back to `demo1234` when `DEFAULT_DEMO_PASSWORD` is unset. All seeded users share this seed password. Do not deploy this default. Require a high-entropy, unique bootstrap secret and rotate the seeded accounts.

### CR-03 — No authenticated per-client API session

The front end only calls `/api/selftest`; it does not use the backend login endpoint. The server stores one process-wide `activeSession`, initially Engineer, rather than a caller-bound authenticated session. Read endpoints such as `/api/state`, `/api/profiles` and `/api/records` have no authentication middleware. `/api/simrig/control` checks the global role, not a verified request identity. This is not secure RBAC for concurrent users or a network-exposed service.

### CR-04 — Audit chain does not substantiate a robust Merkle-log claim

`appendAudit()` truncates each SHA-256 digest to 8 hexadecimal characters (32 bits) and uses a static illustrative Merkle path string. This does not support strong immutable/Merkle-proof assurance claims. A proper implementation needs full-length cryptographic hashes, canonical record encoding, an actual verifiable append-only structure, protected keys where signatures are used, and independent tamper-detection tests.

### CR-05 — Backup digest is not a digital signature

`POST /api/backup` computes SHA-256 over a JSON payload and returns a constant key-fingerprint string. A plain hash is not an ECDSA signature and does not establish signer identity. The UI/report must not claim ECDSA authenticity until a real keypair, secure key custody, signature verification and key lifecycle are implemented and tested.

### CR-06 — Self-test contains hard-coded success outcomes

`runSelfTestSuite()` includes checks with constant `true` results and descriptions that do not execute the underlying hardware or route scenario. The self-test score should be labelled as a software/demo characterization result, not hardware safety proof, production acceptance or standards-compliance verification.

### CR-07 — Software safety runway is not physical safety certification

The 22-check runway evaluates a telemetry object in software, and the default simulated state has many checks healthy. A browser/server Boolean is not an independent safety circuit. Physical interlocks, E-stop, contactor feedback and safe-state behavior require separately engineered and verified hardware.

## 4. Configuration and documentation mismatches

- The parent SIH project records identify Raspberry Pi 3B+ and STM32 NUCLEO-F446RE. The supplied app README/REPORT mention Raspberry Pi 4B and/or STM32G474RE; UI text also refers to STM32F446 and Pi 4. Confirm the as-built host board and exact MCU/board part number before releasing interface documentation.
- The supplied ZIP has no `package-lock.json`; reproducible dependency installation has not been established.
- The source README references `docs/PCB1_MASTER_ENGINEERING_PACKAGE.md`, but that file is absent from the supplied ZIP.
- `metadata.json` advertises server-side Gemini API capability and `@google/genai` is a dependency, but no Gemini API call site was identified in the supplied source search. Treat AI integration as unverified until traced.
- No LICENSE file was supplied. Public visibility does not itself grant third-party reuse rights.

## 5. Verification limitations

The ZIP declares `npm test`, `npm run lint` and `npm run build`. During review, `npm install` could not reach `registry.npmjs.org` (`EAI_AGAIN`); consequently `tsx` was unavailable and the test, type-check and production build could not be run. The supplied progress log and security report are source-authored project notes, not independent verification evidence.

## 6. Recommended remediation order

1. Keep the service on localhost/demo use until CR-01 through CR-07 are closed.
2. Replace the client-side login gate with server-authenticated, caller-bound sessions; enforce authorization on every protected API route.
3. Remove the hard-coded seed-password fallback and rotate all demo credentials.
4. Replace placeholder audit/signature behavior with a verifiable cryptographic design, or relabel the UI as illustrative.
5. Make self-test checks execute real software tests and separate them from physical interlock verification.
6. Confirm the as-built Raspberry Pi and STM32 identities and define the actual hardware transport boundary.
7. Add a package lockfile; run tests, type-check and build in a network-enabled environment and attach CI output.
8. Reconcile the missing PCB master-package reference and add a LICENSE only after the team decides the intended reuse terms.

## 7. Evidence classification

This review supports that the source bundle contains the listed modules and behaviors. It does not certify code security, hardware implementation, measurement accuracy, safety-function behavior, high-current output or IEC conformity.
