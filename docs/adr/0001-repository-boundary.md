<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
PROBANTIA-LABORATORY-BRIDGE — repository foundation
-->

# Decision: bridge to partner laboratories read-only in Probantia Laboratory Bridge

## Context

Closing the loop with real laboratories brings physical risk and other owners' authority. Code that could actuate equipment, mixed into the discovery cycle, would let an agent cross a physical boundary.

## Decision

**What Probantia Laboratory Bridge owns:**

- laboratory request;
- observation manifest;
- verdict reference;
- unavailability record;
- action boundary.

**What it imports:** only Probantia Admission.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| admission of returned evidence | Probantia Admission |
| the cycle that issues requests | Probantia |
| laboratory workflow engines, equipment and operators | the partner facilities |
| hardware autonomy envelopes | the hardware projects that define them |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Physical action stays with the facility owner, person-in-role.
- A partner connection is a separate authorisation with its own agreement.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
