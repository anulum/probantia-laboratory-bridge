<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
PROBANTIA-LABORATORY-BRIDGE — repository foundation
-->

<p align="center">
  <img src="docs/assets/probantia_laboratory_bridge_header.png" width="1280" alt="Probantia Laboratory Bridge — read-only bridge to partner laboratories">
</p>

# Probantia Laboratory Bridge

[![Repository correctness](https://github.com/anulum/probantia-laboratory-bridge/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/probantia-laboratory-bridge/actions/workflows/ci.yml)
[![Documentation](https://github.com/anulum/probantia-laboratory-bridge/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/anulum/probantia-laboratory-bridge/actions/workflows/docs.yml)
[![Coverage](https://codecov.io/gh/anulum/probantia-laboratory-bridge/graph/badge.svg)](https://codecov.io/gh/anulum/probantia-laboratory-bridge)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/probantia-laboratory-bridge)](https://api.reuse.software/info/github.com/anulum/probantia-laboratory-bridge)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17494/badge)](https://www.bestpractices.dev/projects/17494)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/anulum/probantia-laboratory-bridge/badge)](https://scorecard.dev/viewer/?uri=github.com/anulum/probantia-laboratory-bridge)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24905912.svg)](https://doi.org/10.5281/zenodo.24905912)

Probantia Laboratory Bridge is being built to turn simulator loops into laboratory loops without owning a laboratory: requests go out to a partner's own workflow engine, and observation manifests, verdict references and receipts come back, read-only. It covers:

- laboratory requests bound to a frozen frame;
- observation manifests with measured quantities and calibration references;
- references to the facility's verdicts and custody receipts;
- typed unavailability when an expected observation does not exist;
- the action boundary that keeps every physical act with the facility owner.

Probantia Laboratory Bridge is part of the **Scientific Discovery and Experimentation** group (SCIENTIFIC-DISCOVERY-AND-EXPERIMENTATION). The [group and project map](https://github.com/anulum/probantia/blob/main/docs/ecosystem.md) shows the group's seven repositories, their dependencies and where this repository sits.

**What this checkout holds:** the package `probantia-laboratory-bridge`, which prints the declared design and implements none of it, with the repository's validation tooling and documentation. Full foundation qualification is in progress.

There is no request, receive or actuate command, no registered record format, and no laboratory connection, manifest or physical action.

**What does not exist yet:**

- a laboratory request or observation manifest;
- a verdict reference or unavailability record;
- an action boundary implementation;
- a registered record schema;
- any laboratory connection.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Laboratory request | A request to a partner's workflow engine, bound to the frozen frame and its limits |
| Observation manifest | Measured quantities with units, uncertainty and calibration references, read-only |
| Verdict reference | A reference to the facility's own verdict and custody receipt |
| Unavailability record | A typed absence naming the expected observation and the reason |
| Action boundary | The surfaces this bridge may never actuate, and the person-in-role who may |

**Static imports allowed by the design, none of them made yet:** only Probantia Admission. A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

**Records read without importing their code:**

| Source | Records consumed |
|---|---|
| Partner facilities | observation manifests, measured quantities, calibration references and receipts, read-only |
| Autonomy envelopes of hardware projects | the surfaces that require a person in role |

**Planned downstream:** Probantia sends it requests and receives its manifests as data.

**Explicit non-claims and operating boundaries:**

- The bridge never actuates a physical system; the facility owner acts person-in-role.
- Measured and simulated origin are kept apart in every record.
- Operator authorisations and raw shots stay at the facility.
- Any partner connection needs a partner agreement and the owner's word.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every manifest will name its acquisition owner, custodian and evaluator privately, carry measured quantities with units and uncertainty, and return a typed unavailability when an expected observation is absent.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

The [documentation](https://anulum.github.io/probantia-laboratory-bridge/) has a tutorial, the command reference and the validation tooling. Read also [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff). Each release is archived on Zenodo. The DOI badge links the concept DOI, which always resolves to the newest archived release.

**Not claimed:**

- a hosted service or a package on PyPI;
- a laboratory connection, a received observation or any physical action.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-03. Requests for permission: contact the
rightsholder through the contact listed in this repository.
