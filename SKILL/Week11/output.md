# Week 11 – Sampling Parameter Sweep and LLM Output Evaluation

## Objective

To study the effect of Temperature, Top-k and Top-p sampling
parameters on LLM response quality, diversity and generation time
using GPT-2.

## Concepts Learned

- Temperature: Controls the randomness of generated text.
- Top-k Sampling: Restricts token selection to the k most
  probable tokens.
- Top-p Sampling: Selects tokens based on cumulative probability.
- Golden Set: A predefined set of prompts and expected responses
  used for evaluation.
- Failure Analysis: Identifies errors, repetition, irrelevant
  information and incomplete responses.

## Experimental Configuration

| Parameter | Value |
|---|---|
| Model | GPT-2 |
| Device | CPU |
| Temperature | 0.2, 0.5, 0.7, 1.0, 1.2 |
| Top-k | 5, 20, 50 |
| Top-p | 0.50, 0.80, 0.95 |
| Golden Set Prompts | 5 |
| Maximum New Tokens | 80 |
| Random Seed | 42 |
| Total Generations | 225 |

## Golden Set Prompts

| ID | Task |
|---|---|
| G1 | Explain artificial intelligence |
| G2 | Compare supervised and unsupervised learning |
| G3 | Explain three NLP applications |
| G4 | Describe ML model training steps |
| G5 | Summarise a paragraph |

## Experimental Results

All 225 responses were successfully generated and stored in a
CSV file along with sampling parameters and generation times.

## Quality Evaluation

Responses were evaluated based on correctness, relevance,
completeness and repetition.

The evaluation columns include:

- Failure Type
- Severity
- Quality Score (1–5)
- Reviewer Comments

The evaluation was AI-assisted and has not been independently
validated by a human reviewer.

## Failure Analysis

| Failure Type | Description |
|---|---|
| Repetition | Repeated words and sentences |
| Incorrect Information | Factually incorrect explanations |
| Incomplete Response | Missing required information |
| Irrelevant Content | Deviation from the given prompt |
| Instruction Failure | Failure to follow the requested task |

## Observations

- Lower temperatures frequently generated repetitive responses.
- Higher temperatures increased diversity but sometimes
  introduced irrelevant information.
- Top-k and Top-p influenced token selection and response diversity.
- GPT-2 struggled with instruction-following tasks.
- Faster generation did not necessarily indicate better quality.
- Sampling parameters alone cannot guarantee accurate responses.

## Generated Files

- week-11.py
- requirements.txt
- sampling_sweep_results.csv
- sampling_sweep_evaluated.csv
- output.md

## Conclusion

The experiment demonstrated how sampling parameters influence
LLM response quality and diversity. All 225 generations were
successfully completed, and response evaluation highlighted
the importance of appropriate sampling settings and model selection.
