<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
PROBANTIA-LABORATORY-BRIDGE — repository foundation
-->

# Probantia Laboratory Bridge

Probantia Laboratory Bridge is being built to turn simulator loops into laboratory loops without owning a laboratory: requests out to partners' own workflow engines, read-only evidence back. Its current executable surface is the package `probantia-laboratory-bridge`, whose command prints the declared design, and repository validation tooling. It has no request, receive or actuate command, no registered record format and no laboratory connection.

The bridge never actuates a physical system, and a missing observation is a typed record, never a silent gap.

Probantia Laboratory Bridge is part of the **Scientific Discovery and Experimentation** group (SCIENTIFIC-DISCOVERY-AND-EXPERIMENTATION). The [group and project map](https://github.com/anulum/probantia/blob/main/docs/ecosystem.md) shows the group's seven repositories, their dependencies and where this repository sits.

Read the [tutorial](tutorials/first-report.md), [Architecture](ARCHITECTURE.md), [validation tooling](validation-tooling.md), [data boundaries](THREAT_MODEL.md) and the [repository boundary decision](adr/0001-repository-boundary.md).
