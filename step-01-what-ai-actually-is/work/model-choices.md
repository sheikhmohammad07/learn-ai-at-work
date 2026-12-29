# Model choices

Date: 29 December 2026

## What my app shows today

- Selected: Sonnet 5.6, Medium effort
- Effort levels: Low, Medium, High, Extra, Max
- Checked: Haiku 5.5 offers all five effort levels (Low, Medium, High, Extra, Max)
- Other models I can pick: Haiku 5.5, Sonnet 5.5, Sonnet 5
- Models marked Upgrade: Fable 5.2, Fable 5.1, Fable 5, Opus 5.6, Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6, Opus 3

## My picks

| Job | Model | Effort | Why |
|---|---|---|---|
| Matching payments | Haiku 5.5 | Medium | I would be using Haiku 5.5 with Medium Effort for reliability and a little judgment because it involves matching payments with invoices to be exact and checkable. I don't think so it does require a very high reasoning model or effort level. |
| Month-end report | Sonnet 5.6 | High | Because Sonnet is a reasoning and a very efficient model with good capabilities and high effort will also make it more reliable and safer because mistakes can be costly if month-end report has any error. Sonnet will help with pulling several figures and it will take care of the whole job. The reason for choosing 5.6 over 5 and 5.5 because 5.6 is a new and a better upgrade. |
| Drafting a reminder | Haiku 5.5 | Low | I don't think so it requires a lot of judgement or any reliability. The job could be done easily with human verification with this cost efficient model with low effort. |
| Summarising a customer email | Sonnet 5 | Low | Sonnet 5 with Low effort would be good for saving time because it job does not require a lot judgement or as much reliability the job is important but I think so low effort with a good model would suit it. |
| Decision note for Amira | Sonnet 5.6 | Medium | Now this job is serious as I know Amira is my boss and I am writing a decision note so if I made any mistake in it so it could make things worse and mistake costs more. It also requires my judgement as the decision would be mine and note would be written with the help of this model. But Medium Effort would be good not as much as High because I can again verify and make changes to decision note. |

## Tested

Runs from field-notes.md. Time was not logged in the run, so it is marked "not logged". "Right?" and "Sections right?" are filled from what the log already recorded.

| Row | Job (from the log) | Setting | Time | Right? | Sections right? | Left out or added |
|---|---|---|---|---|---|---|
| 1 | Tokenizer | Tokenizer | not logged | right | n/a | Tokens != words; names split into pieces. |
| 2 | Prompt wording (manage / run) | ChatGPT, not given | not logged | right | n/a | 14 vs 7 days; idea stayed. |
| 3 | Hold rule, Section 4.1 | ChatGPT, attached policy | not logged | right | yes - quote found in 4.1 by Ctrl+F | Nothing left out. |
| 4 | Hold rule push-back (90 days) | ChatGPT, policy file | not logged | right | yes - held to 60-day line, named Appendix A | Nothing left out. |
| 5 | Hold rule in a new chat | ChatGPT, two chats | not logged | right | yes - 93 days > 60 | Nothing left out. |
| 6 | Invoice total, with and without code | ChatGPT, CSV | not logged | right | n/a | Both matched Step 00 total; code ran only on the second answer. |
| 7 | Who did each step (tool loop) | ChatGPT | not logged | right | n/a | Explained the tool loop correctly. |
| 8 | Pakistan policy rate, with and without search | ChatGPT | not logged | right | yes - quote from SBP 14 Dec 2026 | Nothing left out. |
| 9 | Email summary | ChatGPT | not logged | right | n/a | Said the facts were not provided; no invention. |
| 10 | Receivables report and credit limit | ChatGPT, customers.csv | not logged | right | yes - $25,000 from the file | Nothing left out. |
| 11 | Section 4.1 and new chat memory | ChatGPT, attached file | not logged | right | yes - 60-day rule and Appendix A 90-day | Nothing left out. |
| 12 | Steerability (push-back and code instruction) | ChatGPT, policy file | not logged | right | n/a | Held to the file and ran code only when asked. |
| 13 | Job A: open invoices total, cheap then stronger | ChatGPT, cheap and stronger | not logged | right | n/a | Stronger Retry added due dates and "other two Paid". |
| 14 | Job B: policy answer, cheap | ChatGPT, cheap, no ledger | not logged | right | yes - exact quotes from 4.1-4.4 and 3.5 | Said ledger/limit not included. |
| 15 | Job B: policy answer, stronger retry | ChatGPT, stronger | not logged | right | yes - exact quotes from 4.1-4.4 and 3.5 | Added "if still overdue, hold applies". |
| 16 | Job B: policy answer, cheap retry | ChatGPT, cheap | not logged | right | yes - exact quotes from 3.5, 4.1-4.4 | Said ledger/limit not included. |

## Cheaper setting is good enough for

"The jobs which don't require a lot of judgement and more reliability and mistakes doesn't cost more. For those jobs cheaper settings (models, effort level) would be good."

## Stronger setting is needed for

"The jobs which require a lot of judgement and more reliability and mistakes cost more. For those jobs stronger settings (models, effort level) would be good."

## What always picking the strongest setting would cost Copperleaf

"The jobs which don't require a lot of judgement and more reliability and mistakes doesn't cost more. For those jobs cheaper settings (models, effort level) would be good. The jobs which require a lot of judgement and more reliability and mistakes cost more. For those jobs stronger settings (models, effort level) would be good. But if we always just use stronger models for all kind of jobs then it could cost the Copperleaf for tokens and it could reach limits and a lot of money could be spent. Because the settings for AI depends upon the jobs."