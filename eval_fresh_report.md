# Axon routing evaluation

Axon matched the expected tier on **162 of 218 prompts (74.31%)** in its best recorded run on the [labeled routing benchmark](eval/prompts.csv). The LLM Judge used `gpt-5.4-mini`.

| Routing metric | Matches | Rate |
| --- | ---: | ---: |
| **Overall tier match** | **162/218** | **74.31%** |
| Gate tier match | 12/12 | 100.00% |
| Judge tier match | 150/206 | 72.82% |

Overall tier match combines the Gate and Judge decisions. All 206 Judge calls succeeded. The run had zero classification errors and zero fallback decisions.

## Judge rubric agreement

Each metric counts exact matches with the benchmark reference labels across all 206 Judge decisions.

| Metric | Matches | Agreement |
| --- | ---: | ---: |
| Blast radius | 168/206 | 81.55% |
| Irreversibility | 203/206 | 98.54% |
| Reasoning depth | 120/206 | 58.25% |
| Ambiguity | 151/206 | 73.30% |

### Reasoning depth by reference band

| Reference band | Judge Low | Judge Medium | Judge High | Agreement |
| --- | ---: | ---: | ---: | ---: |
| Low | 98 | 0 | 1 | 98.99% (98/99) |
| Medium | 58 | 12 | 1 | 16.90% (12/71) |
| High | 7 | 19 | 10 | 27.78% (10/36) |
