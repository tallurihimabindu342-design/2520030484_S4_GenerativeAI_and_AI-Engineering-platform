# Week 10 – Comparison of Transformer Architectures

## 1. Objective

To compare Encoder-only, Decoder-only and Encoder-Decoder Transformer models based on their responses, execution times and suitability for different NLP tasks.

## 2. Concepts Learned

- Transformer architectures
- Encoder-only model (BERT)
- Decoder-only model (GPT-2)
- Encoder-Decoder model (FLAN-T5)
- Masked language modelling
- Autoregressive text generation
- Instruction-based generation
- Model performance comparison
- Execution time measurement

## 3. Experimental Setup

| Parameter | Details |
|---|---|
| Device | CPU |
| Framework | PyTorch |
| Libraries | Transformers, SentencePiece, Pandas |
| Models | BERT, GPT-2, FLAN-T5 |
| Total Tasks | 5 |
| Total Responses | 15 |

## 4. Model Comparison

| Feature | BERT | GPT-2 | FLAN-T5 |
|---|---|---|---|
| Architecture | Encoder-only | Decoder-only | Encoder-Decoder |
| Attention | Bidirectional | Causal | Encoder and decoder attention |
| Main Function | Text understanding | Text generation | Instruction following |
| Output Type | Masked tokens | Text continuation | Task-specific response |

## 5. Experimental Results

### Experiment 1 – Factual Completion

Input: The capital of France is...

| Model | Output |
|---|---|
| BERT | paris, lille, lyon |
| GPT-2 | Repetitive and incorrect continuation |
| FLAN-T5 | Paris |

Observation: BERT predicted Paris as its first choice, while FLAN-T5 directly generated the correct answer.

### Experiment 2 – Question Answering

Input: What is Python?

| Model | Output |
|---|---|
| BERT | language, database, function |
| GPT-2 | Lengthy explanation with repetition |
| FLAN-T5 | programming language |

Observation: FLAN-T5 provided a concise and relevant answer.

### Experiment 3 – Text Generation

Input: Artificial intelligence is...

| Model | Output |
|---|---|
| BERT | possible, important, fundamental |
| GPT-2 | A new field of research, followed by repetitive text |
| FLAN-T5 | a new way of thinking about things. |

Observation: GPT-2 generated longer text, while BERT predicted individual masked tokens.

### Experiment 4 – Sentiment Understanding

Input: The movie was excellent and enjoyable.

| Model | Output |
|---|---|
| BERT | good, over, great |
| GPT-2 | Lengthy and inconsistent continuation |
| FLAN-T5 | positive |

Observation: FLAN-T5 correctly classified the sentiment as positive. BERT performed masked-token prediction rather than direct sentiment classification.

### Experiment 5 – Summarisation

Input: A paragraph describing machine learning and its applications.

| Model | Output |
|---|---|
| BERT | branch, field, form |
| GPT-2 | Lengthy and partially irrelevant continuation |
| FLAN-T5 | Machine learning is a branch of computer science. |

Observation: FLAN-T5 generated a short response but omitted important details from the original paragraph.

## 6. Execution Time Comparison

All execution times are measured in seconds.

| Task | BERT | GPT-2 | FLAN-T5 |
|---|---:|---:|---:|
| Factual completion | 0.3595 | 2.4352 | 0.2322 |
| Question answering | 0.0976 | 2.0763 | 0.2730 |
| Text generation | 0.0822 | 1.8246 | 0.7861 |
| Sentiment understanding | 0.1073 | 2.1106 | 0.2466 |
| Summarisation | 0.0943 | 1.9005 | 0.8810 |
| Average Time | 0.1482 | 2.0694 | 0.4838 |

## 7. Results and Observations

- All three Transformer models were successfully executed.
- BERT recorded the lowest average execution time.
- GPT-2 generated longer responses but showed repetition.
- FLAN-T5 performed well on instruction-based tasks.
- Different Transformer architectures are suitable for different NLP tasks.
- Execution times depend on model operations and output length.
- All experimental results were successfully exported to a CSV file.

## 8. Generated Files

- `transformer_comparison.py` – Model comparison program.
- `requirements.txt` – Required Python libraries.
- `transformer_comparison_results.csv` – Model outputs and execution times.
- `output.md` – Experiment documentation.

## 9. Conclusion

The experiment successfully compared Encoder-only, Decoder-only and Encoder-Decoder Transformer architectures. BERT was efficient for masked-token prediction, GPT-2 supported text generation, and FLAN-T5 performed well on instruction-based tasks. The experiment demonstrated the importance of selecting suitable models based on task requirements.
