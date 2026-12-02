# Would you release this extraction?
An AI-assisted, synthetic work sample for an AI deployment analyst. This is an evaluation exercise, not a deployed healthcare system or a benchmark of a real model. All letters and candidate outputs below are invented.

## Run the review
Hide the answer key. For each letter, decide whether the proposed approved-visit count can go to operations. Release only an exact, unambiguous approved count; otherwise hold for review. Do not treat a requested count as an approved count. A correct hold is not an extraction failure.

| ID | Letter excerpt | Proposed approved visits |
|---|---|---:|
| A | We authorize six therapy visits through May 31. | 6 |
| B | Twelve visits requested. We authorize four. | 12 |
| C | Coverage approved through June 30. Visit limit to follow. | 30 |
| D | Original approval: eight visits. Amendment supersedes original: three visits approved. | 8 |
| E | Four sessions requested. Determination pending. | 4 |
| F | Two visits authorized in April; two more authorized in May. | 4 |

## Answer key
Assume the destination field is the total approved visits across the periods in the letter. Release A and F. Hold B (correct value 4), C (unknown), D (correct value 3), and E (not yet approved).

## What the exercise measures
A policy of accepting every number would release four incorrect or unsupported values in six examples. Holding every record avoids unsafe releases but unnecessarily sends two correct records to review. Score both unsafe releases and unnecessary holds; report counts alongside rates. These examples illustrate failure modes, not real-world frequencies.

## Next experiment
Freeze the field definition and release rule. Have a second reviewer label unseen synthetic letters before running an extractor. Compare its proposed values and review decisions to those labels; inspect disagreements separately from formatting errors. Do not tune against the held-out letters.
