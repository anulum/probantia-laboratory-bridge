<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
PROBANTIA-LABORATORY-BRIDGE — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- the package `probantia-laboratory-bridge`, whose command prints the declared design;
- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of Probantia Laboratory Bridge is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Request.** A request bound to a frozen frame goes to the partner's own workflow engine.
2. **Facility.** The facility decides and acts under its own authority, person-in-role.
3. **Return.** Observation manifests, verdict references and receipts return read-only, or a typed unavailability.
4. **Admission.** Returned evidence is admitted like any other submission.

## Ownership

**This project owns** the planned Probantia Laboratory Bridge records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| admission of returned evidence | Probantia Admission |
| the cycle that issues requests | Probantia |
| laboratory workflow engines, equipment and operators | the partner facilities |
| hardware autonomy envelopes | the hardware projects that define them |

## Interpretation

- **A bridge, not a laboratory.** It moves requests and evidence; it controls no equipment.
- **Absence is typed.** A missing observation is a record, never a silent gap.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
