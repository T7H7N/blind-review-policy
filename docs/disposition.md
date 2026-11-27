# Decide what to do with a finding

The default threat model is a diligent operator or scheduled job that can omit a step, use an ordinary input incorrectly, or miss a failed operation. Ask what the operator would actually see. An error buried in a file nobody normally opens can still produce a silent failure.

| Report from the export review | Check | Disposition |
|---|---|---|
| The total is correct, but one accepted item is missing. | Compare item IDs. The output has A, A, C for the accepted set A, B, C, and displays success. | Fix now if confirmed. Recheck both membership and multiplicity on the repaired snapshot. |
| The input file might disappear during a run. | The run stops, identifies the missing input, and displays a failure. There is no observed incident needing a new recovery rule. | Record the visible failure as a limitation. Reopen if it occurs and the existing response proves inadequate. |
| A retry might duplicate an item. | The cited line belongs to the initial export; the retry uses a different path. A trace of that retry returns A, B, C exactly once. | Discard this finding with the trace. Keep the input so the claim remains checkable. |
| A caller could supply an invented record type. | The type is outside the supported contract and there is no record of it being accepted. | Document the boundary and the evidence that would warrant revisiting it. |

Use one row per distinct failure. Group reports only when their input, result, and underlying cause agree. A maintainer who chooses another repair records how it meets the original acceptance condition. If the change alters the requested outcome, take that decision back to the owner.

A silent failure can be established from a source trace or a repeatable check using a supported input. A deliberately hostile actor calls for a separate threat model if the product must handle one. Do not count hypothetical attacks as observed incidents in this review.
