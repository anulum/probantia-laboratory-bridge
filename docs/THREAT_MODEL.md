<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
PROBANTIA-LABORATORY-BRIDGE — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- observation manifests;
- verdict references and receipts;
- facility responses.

They grant no authority to:

- actuate equipment;
- accept a measurement without its calibration reference;
- treat a simulated value as measured.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| An agent reaching a physical control surface | The bridge has no write path to equipment; listed surfaces need a person in role |
| A simulated value presented as measured | Measured and simulated origin are separate fields in every record |
| A missing observation treated as zero | A missing observation is a typed unavailability with its expected identity |

## Residuals named, not removed

- **Facility practice.** The bridge cannot verify how a facility operated its equipment beyond what its receipts state.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
