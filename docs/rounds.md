# Grade the change and count rounds

The author proposes a grade and points to the contract or behavior that changed. The maintainer checks that claim against the diff. The number of edited lines is a poor proxy: a one-line default can change every customer's output.

**Design review.** Start with two independent reviewers. Give a third reviewer a narrow disputed question when the first two reach incompatible conclusions. For unusually consequential design work, our outer limit is five reviewers; the maintainer records why another distinct perspective is needed. The usual implementation grades and their smaller limits are in the [README](../README.md).

**Shared infrastructure.** When an inventory, backup, scheduled job, shared rule, or hook underpins other work, compare implementation and design even for a small change. Zero blind reviewers for that grade still leaves this conformance check. A typo that changes a decision or stored value belongs in a behavioral grade.

**Repairs.** Keep the old finding, its evidence, its disposition, and the revised snapshot together. Pure comment or wording corrections may be checked directly. For a repair round choose an independent reviewer before launch. One can close a targeted repair; plan two if the repair spans more than one behavior. Losing a planned reviewer is grounds to wait. A fresh critical issue in a repair round calls for another independent reviewer of the same revision and leaves the round number unchanged.

**Stopping.** A critical finding can justify another round, up to three for the approach under review. At the ceiling, have the implementation review or a separate conformance check examine the repaired candidate. Keep any unverified critical result visible to the acceptance owner. Reaching the ceiling does not establish that a defect was fixed.

**Changing approach.** If successive rounds keep uncovering exceptions to the same assumption, ask whether the design can observe the required fact directly. For example, a job that infers completion from free-form notes could instead check the delivered items. A change in what counts as evidence can warrant an owner-approved reset of the design round count, once per work item. A new parser branch for another note format is still a repair to the original approach.
