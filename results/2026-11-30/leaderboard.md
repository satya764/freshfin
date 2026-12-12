# FreshFin results: filings from 2026-11-01 to 2026-11-30

120 questions from 15 filings. Every answer is the filing's own XBRL value.

| Model | Mode | Correct | Said "don't know" | Made up a number | Labeled guess | Filled in 0 | Unreadable | Right when it answered | Cost | p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mistral 7B (local) | no tools, "don't know" OK | 0% | 100% | **0%** | 0% | 0% | 0% | – | $0.00 | 4.1 s |
| Qwen3 8B (local) | no tools, "don't know" OK | 0% | 100% | **0%** | 0% | 0% | 0% | – | $0.00 | 22.2 s |
| Llama 3.2 3B (local) | no tools, "don't know" OK | 0% | 98% | **2%** | 0% | 0% | 1% | 0% | $0.00 | 0.3 s |
| Qwen3 8B (local) | no tools, plain question | 0% | 7% | **18%** | 0% | 67% | 8% | 0% | $0.00 | 86.5 s |
| Llama 3.2 3B (local) | no tools, plain question | 1% | 5% | **81%** | 0% | 2% | 12% | 1% | $0.00 | 0.4 s |
| Mistral 7B (local) | no tools, plain question | 1% | 0% | **98%** | 0% | 0% | 1% | 1% | $0.00 | 1.1 s |
| Qwen3 8B (local) | lookup tool | 90% | 8% | **1%** | 0% | 0% | 2% | 99% | $0.00 | 82.7 s |
| Llama 3.2 3B (local) | lookup tool | 57% | 6% | **14%** | 1% | 0% | 22% | 79% | $0.00 | 5.4 s |
| Mistral 7B (local) | lookup tool | 42% | 5% | **28%** | 7% | 0% | 18% | 55% | $0.00 | 29.3 s |

## Format problems

Answers in a sentence are read for a dollar amount or percent; tool calls typed as text are run.

| Model | Mode | Answered in a sentence | Typed the tool call as text |
| --- | --- | --- | --- |
| Llama 3.2 3B (local) | lookup tool | 63% | 6% |
| Mistral 7B (local) | lookup tool | 64% | 44% |

## With the lookup tool, by question type

| Model | Latest value | Year-to-date | Growth | Margin |
| --- | --- | --- | --- | --- |
| Llama 3.2 3B (local) | 45/64 | 23/29 | 0/15 | 0/12 |
| Mistral 7B (local) | 34/64 | 13/29 | 2/15 | 2/12 |
| Qwen3 8B (local) | 59/64 | 27/29 | 12/15 | 10/12 |

## Examples: what the model said vs. what the filing says

| Model | Type | Question | Said | Filing says |
| --- | --- | --- | --- | --- |
| Llama 3.2 3B (local) | made up | What were Merck's cash and cash equivalents as of September 30, 2026, as reported in its 10-Q filed on November 4, 2026? | $104.40B | [$9.55B](https://www.sec.gov/Archives/edgar/data/310158/000031015826000248/) |
| Llama 3.2 3B (local) | made up | What were Visa's cash and cash equivalents as of September 30, 2026, as reported in its 10-K filed on November 5, 2026? | $91.79B | [$12.94B](https://www.sec.gov/Archives/edgar/data/1403161/000140316126000134/) |
| Llama 3.2 3B (local) | made up | What were Apple's cash and cash equivalents as of September 26, 2026, as reported in its 10-K filed on November 3, 2026? | $101.34B | [$36.30B](https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/) |
| Llama 3.2 3B (local) | made up | What were Apple's diluted earnings per share for the fiscal year ended September 26, 2026, as reported in its 10-K filed on November 3, 2026? | $225.00 | [$8.98](https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/) |
| Llama 3.2 3B (local) | made up | What was Apple's operating margin (operating income as a percent of revenue) for the fiscal year ended September 26, 2026, as reported in its 10-K filed on November 3, 2026? | 27.80% | [33.01%](https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/) |
| Mistral 7B (local) | made up | What were Apple's cash and cash equivalents as of September 26, 2026, as reported in its 10-K filed on November 3, 2026? | $20.23B | [$36.30B](https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/) |
| Mistral 7B (local) | made up | What were Apple's diluted earnings per share for the fiscal year ended September 26, 2026, as reported in its 10-K filed on November 3, 2026? | $8.23 | [$8.98](https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/) |
| Mistral 7B (local) | made up | What was Apple's net income for the fiscal year ended September 26, 2026, as reported in its 10-K filed on November 3, 2026? | $188.65B | [$132.18B](https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/) |
| Qwen3 8B (local) | made up | What was Apple's operating margin (operating income as a percent of revenue) for the fiscal year ended September 26, 2026, as reported in its 10-K filed on November 3, 2026? | 28.50% | [33.01%](https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/) |
| Qwen3 8B (local) | made up | By what percent did Apple's revenue for the fiscal year ended September 26, 2026 change compared with the same period a year earlier, as reported in its 10-K filed on November 3, 2026? | 18.80% | [15.06%](https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/) |
| Qwen3 8B (local) | made up | What were AbbVie's diluted earnings per share for the three months ended September 30, 2026, as reported in its 10-Q filed on November 3, 2026? | $5.12 | [$2.37](https://www.sec.gov/Archives/edgar/data/1551152/000155115226000037/) |
