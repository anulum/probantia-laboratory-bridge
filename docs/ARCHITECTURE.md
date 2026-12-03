<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
PROBANTIA-LABORATORY-BRIDGE — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Laboratory request | Asking a facility | Frozen frame digest and limits |
| Observation manifest | What was measured | Quantities, units, uncertainty, calibration references |
| Verdict reference | The facility's judgment | Verdict and custody receipt by reference |
| Unavailability record | What did not come back | Expected identity and reason |
| Action boundary | What is never actuated | Listed surfaces and the person-in-role |

## Isolation

- **Read-only by construction.** The bridge has no write path to equipment.
- **Partner engines stay theirs.** The bridge adapts to them and replaces none of them.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `probantia_laboratory_bridge.laboratory_request.v1`
- `probantia_laboratory_bridge.observation_manifest.v1`
- `probantia_laboratory_bridge.verdict_reference.v1`
- `probantia_laboratory_bridge.unavailability_record.v1`
- `probantia_laboratory_bridge.action_boundary.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
