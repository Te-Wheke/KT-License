# KT License — Interpretations (Draft)

**Status: draft for discussion. This document is not part of KT License 1.0
and does not change its obligations.** It records how the licence is intended
to be read and adopted, and the questions still to be settled before an
updated version. The frozen official version 1.0 file is `KT-License.xml`;
`LICENSE` is its plain-text form.

## The adoption model: fixed core, local schedule

KT License 1.0 is a template, but not a text each project rewrites. It works
in two layers:

1. **KT Core 1.0** — the fixed licence text. Kaitiakitanga, collective
   authority, the work remaining bound to its whakapapa, benefit returning
   to the source community, no unauthorised commercial exploitation, and
   derivatives carrying the same obligations. This is the text submitted to
   SPDX under the proposed identifier `KT-License`.
2. **Tikanga Schedule** — a separate file (`TIKANGA-SCHEDULE.md`, from
   `TIKANGA-SCHEDULE-TEMPLATE.md`) where each adopting group records its own
   arrangements: who the kaitiaki are, who can grant permission, how
   decisions are made, what counts as commercial use, how benefits return,
   how disputes are handled, and any local restrictions.

One recognisable core, many locally governed expressions. If a group changes
the core obligations themselves, that is a derivative licence and needs its
own name, with a note that it is based on KT License 1.0. Calling a changed
text `KT-License` would break the shared meaning the identifier is meant to
carry, for people and for licence scanners alike.

## SPDX status and identifiers

- Proposed SPDX identifier: `KT-License`. Licence name as submitted:
  `KAITIAKI`. Steward: Tuhura Marama o Aotearoa.
- Inclusion in the SPDX License List was requested in February 2025. The
  licence is **not yet on the SPDX License List**, and nothing in this
  repository should be read as claiming SPDX approval.
- Until it is listed, projects adopting KT License 1.0 should tag files with
  a local reference and include the full text, for example:

  ```text
  SPDX-License-Identifier: LicenseRef-KT-License-1.0
  ```

  with `LICENSE` and the project's `TIKANGA-SCHEDULE.md` in the repository.
  This keeps machine-readable tagging honest while the SPDX request is
  unresolved.

### No Māori licence on the SPDX License List yet

Checked on 31 December 2026 against the
[SPDX License List](https://spdx.org/licenses/), version 3.29.0: searching
the list's licence names and identifiers for Māori/Maori, Kaitiaki,
Aotearoa, New Zealand, Taiuru, Indigenous, and `KT-License` returned no
matches. We found no Māori licence currently on the SPDX License List.

Māori licences exist outside the list, including
[Te Hiku Media's Kaitiakitanga License](https://blog.papareo.nz/a-practical-guide-to-creating-your-own-stewardship-license/),
under which use follows tikanga and benefits return to the source
community, and
[Karaitiana Taiuru's six Kaitiakitanga Māori Data Sovereignty Licences](https://www.taiuru.co.nz/maori-data-sovereignty-licences/)
(2021), adapted from Te Hiku Media's licence. Neither carries an SPDX
identifier.

KT License is therefore not duplicating an existing Māori SPDX licence. If
it is accepted onto the list, it would be the first Māori licence there that
we are aware of. Note that SPDX listing is also distinct from OSI approval:
listing provides a standard identifier, name, text, and permanent URL so
tools can recognise a licence, while OSI approval is recorded separately.

## Reading the core terms

These notes describe the intent already expressed in the version 1.0 text.
They clarify; they do not add new obligations.

- **Taonga tuku iho, not a commodity.** The work is treated as an inherited
  treasure under kaitiakitanga. Use is permitted in accordance with tikanga
  Māori and the principles in the licence — permission is real, but it is
  conditional, not unconditional.
- **Whakapapa travels with the work.** Copies and derivatives remain bound
  to the work's origins. Separating a work from its whakapapa, claiming
  ownership over it, or restricting it away from its source community is
  outside the permission granted.
- **Kaitiaki authority.** Those who uphold the work's integrity — kaitiaki,
  descendants, and holders of its mauri — guide its direction and determine
  the appropriateness of modifications. The tikanga schedule names who they
  are for a given work and how to reach them, so authority is identifiable
  rather than assumed.
- **Modification is contemplated, within tikanga.** The licence grants use,
  distribution, and modification in accordance with its principles, and
  expects changes to respect the work's whakapapa and intent. Passages
  saying the work cannot be altered, reformatted, or extracted are read
  together with that grant: what is prohibited is alteration that detaches
  the work from its foundations or weakens its mana, tapu, or
  rangatiratanga — not every change as such. This tension should be made
  explicit in an updated version.
- **Not a commodity, not simply restricted.** The closing statement holds
  both sides: the taonga is not for sale as a commodity, and it is not
  locked away either. Sharing is expected where its purpose is understood
  and respected.

## Questions to settle before an updated version

Recorded here so they are decided deliberately, with feedback, rather than
by accident. A clarified release that does not change obligations could be
version 1.1; materially changed obligations should be version 2.0.

1. **Commercial use** — prohibited outright, or permitted with kaitiaki
   approval and benefit-sharing? The schedule template asks each adopter to
   state a position; the core should say what the default is.
2. **Breach** — what happens after a breach: notice, an opportunity to put
   it right, termination of permission, and restoration?
3. **Warranty and liability** — the version 1.0 text is silent. Adopters
   sharing software need to know where they stand.
4. **Patents and trademarks** — whether any patent or trademark rights are
   granted, withheld, or unaffected.
5. **Data and AI** — extraction, scraping, and use in training or evaluating
   models, including data derived from the work.
6. **Notices** — exactly which attribution and licence notices must travel
   with copies and derivatives, in source and in distributed form.
7. **Derivatives** — confirming derivatives remain under KT License 1.0 with
   their own tikanga schedule.
8. **Language precedence** — if the te reo Māori and English texts differ,
   which prevails.
9. **Canonical details** — the XML dates version 1.0 to 28 February 2025
   while another copy says 1 March 2025; the name is recorded as `KAITIAKI`
   while the document is titled "Kaitiaki License"; and the text contains
   both `SPDX-License-Identifier: KT-License` and
   `SPDX-Identifier: LicenseRef-KT`. One canonical form of each should be
   recognised in the SPDX candidate text, without rewriting the frozen
   version 1.0 file.
10. **SPDX candidate XML** — a cleaned submission file with the empty
    `crossRef`, `standardLicenseHeader`, and `notes` fields resolved, kept
    separate from the frozen official XML until an updated version is
    published.

## Feedback

Feedback on these interpretations is welcomed, particularly from kaitiaki,
adopters, and people working in Māori data sovereignty. Open an issue in
this repository, or contact the steward. Nothing here claims endorsement by
any organisation.
