# 0002: One licence for the code, AGPL-3.0-or-later, from this record on

**Decision:** from the commit that adds this record, the code of this repository is licensed AGPL-3.0-or-later as a
whole; every version published before it stays available under Apache-2.0. Prose stays under CC BY 4.0.

**Status:** accepted, 2026-12-09; the cut is the commit that adds this record. **Shape:** [decision record](https://github.com/Tewf/reader-ergonomics-software-design/blob/8896e91b1a354a565bb0266a26b314329d82db98/shapes/decision-record.md).
**Proposed in:** no proposal; it follows [law-oracle's decision 0005](https://github.com/demolombe/law-oracle/blob/master/decisions/0005-one-licence-for-the-code-agpl.md).

## Context

This repository holds the translator: a model writes a statute as code and puts a verdict back into words, and
[law-oracle](https://github.com/demolombe/law-oracle) accepts or refuses the result. The two are parts of one offer,
sold as a subscription beside public code. On 9 Dec. 2026 law-oracle took one licence for its code, the AGPL. This
repository was still under Apache-2.0, which lets anyone close a copy of the translator and sell it as a service.

The Linux kernel is under the GPL for its whole tree, version 2 only. That licence binds whoever distributes copies.
This code is meant to run as a service, and a host that modifies it distributes nothing: section 13 of the AGPL is the
clause that reaches that case.

## Decision

- `LICENSE` holds the text of the GNU AGPL, version 3. From the cut, every code file of this repository is under
  AGPL-3.0-or-later, whenever it was first written.
- Every version published before the cut stays available under Apache-2.0, whose text is now
  [LICENSES/Apache-2.0.txt](../LICENSES/Apache-2.0.txt). A licence granted is not taken back from copies made under it.
- A contribution is taken under the same licence as the repository.

## Options

| Option | Consequences | Outcome |
|---|---|---|
| AGPL-3.0-or-later for the code, from the cut | the same licence as law-oracle; a host of a modified translator must offer its source | chosen |
| Stay under Apache-2.0 | the widest reuse; the translator can be closed while the oracle cannot | rejected |
| GPL-3.0, the kernel's family | covers copies that are distributed; does not reach a modified version run as a service | rejected |

## Consequences

- Good: the two parts of the offer carry one licence.
- Bad: a firm that refuses AGPL code refuses this repository; the versions published before the cut can still be taken
  under Apache-2.0 and closed.
- To keep it true: `LICENSE` is the AGPL text and the README says the same sentence. Every commit before the cut is
  the maintainer's (`git shortlog -sn --all` names one author), so no other author's agreement was needed.

## See also

[decisions/](README.md) · [README, Licence](../README.md#licence).
