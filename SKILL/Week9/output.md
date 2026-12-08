# Week 9 – Visualizing Real Attention Weights in BERT and GPT-2

## 1. Objective

To extract, visualize, and compare real attention weights from pretrained BERT and GPT-2 models using PyTorch, Hugging Face Transformers, and Matplotlib.

## 2. Concepts Learned

- Transformer attention mechanism
- Pretrained BERT and GPT-2 models
- Bidirectional attention
- Causal attention and masking
- Tokenization
- Attention weight matrices
- Multi-Head Attention
- Attention heatmap visualization
- Layer and head selection
- Row-wise attention normalization

## 3. BERT Attention Visualization

The pretrained `bert-base-uncased` model was used to extract and visualize bidirectional attention weights.

**Input Sentence:** The student is learning Python.

**Tokens:** [CLS], the, student, is, learning, python, ., [SEP]

### Experimental Results

| **Parameter** | **Value** |
| --- | --- |
| Model | bert-base-uncased |
| Number of Tokens | 8 |
| Number of Layers | 12 |
| Heads per Layer | 12 |
| Total Attention Heads | 144 |
| Selected Layer | 1 |
| Selected Head | 1 |
| Attention Shape | [1, 12, 8, 8] |
| Attention Matrix | 8 × 8 |
| Heatmap Color | Blues |

### Observation

BERT uses bidirectional attention, allowing tokens to attend to both preceding and following tokens. The attention weights were successfully visualized using a blue heatmap.

## 4. GPT-2 Attention Visualization

The pretrained GPT-2 model was used to extract and visualize causal attention weights.

**Input Sentence:** The student is learning Python.

**Tokens:** The, student, is, learning, Python, .

### Experimental Results

| **Parameter** | **Value** |
| --- | --- |
| Model | GPT-2 |
| Number of Tokens | 6 |
| Number of Layers | 12 |
| Heads per Layer | 12 |
| Total Attention Heads | 144 |
| Selected Layer | 1 |
| Selected Head | 1 |
| Attention Shape | [1, 12, 6, 6] |
| Attention Matrix | 6 × 6 |
| Heatmap Color | Reds |

### Attention Matrix

| **Token** | **The** | **student** | **is** | **learning** | **Python** | **.** |
| --- | --- | --- | --- | --- | --- | --- |
| The | 1.0000 | 0 | 0 | 0 | 0 | 0 |
| student | 0.7923 | 0.2077 | 0 | 0 | 0 | 0 |
| is | 0.7819 | 0.1341 | 0.0840 | 0 | 0 | 0 |
| learning | 0.5737 | 0.2032 | 0.1191 | 0.1040 | 0 | 0 |
| Python | 0.3244 | 0.0913 | 0.1024 | 0.2741 | 0.2078 | 0 |
| . | 0.5815 | 0.0690 | 0.0616 | 0.1361 | 0.1299 | 0.0218 |

### Observation

GPT-2 uses causal attention, allowing tokens to attend only to themselves and previous tokens. The zero values above the main diagonal demonstrate causal masking.

## 5. Multiple Attention Heads Visualization

An interactive program was implemented to select a model, enter a sentence, choose a layer, visualize all attention heads, and inspect an individual head.

### Experimental Configuration

| **Parameter** | **Value** |
| --- | --- |
| Selected Model | GPT-2 |
| Input Sentence | This is Gen AI course |
| Number of Tokens | 5 |
| Number of Layers | 12 |
| Heads per Layer | 12 |
| Total Attention Heads | 144 |
| Selected Layer | 5 |
| Selected Head | 1 |
| Heatmap Arrangement | 3 × 4 |
| Color Map | Viridis |

### Selected Attention Matrix

| **Token** | **This** | **is** | **Gen** | **AI** | **course** |
| --- | --- | --- | --- | --- | --- |
| This | 1.0000 | 0 | 0 | 0 | 0 |
| is | 0.9150 | 0.0850 | 0 | 0 | 0 |
| Gen | 0.3391 | 0.5769 | 0.0840 | 0 | 0 |
| AI | 0.2705 | 0.7023 | 0.0224 | 0.0048 | 0 |
| course | 0.1379 | 0.8519 | 0.0022 | 0.0035 | 0.0045 |

### Highest Attention Relationships

| **Query Token** | **Highest Attention Token** | **Attention Weight** |
| --- | --- | --- |
| This | This | 1.0000 |
| is | This | 0.9150 |
| Gen | is | 0.5769 |
| AI | is | 0.7023 |
| course | is | 0.8519 |

### Row-Wise Attention Sum

| **Token** | **Sum** |
| --- | --- |
| This | 1.0000 |
| is | 1.0000 |
| Gen | 1.0000 |
| AI | 1.0000 |
| course | 1.0000 |

All attention weights were successfully normalized, with each row summing to approximately 1.

## 6. Comparison Between BERT and GPT-2

| **Feature** | **BERT** | **GPT-2** |
| --- | --- | --- |
| Architecture | Encoder-only | Decoder-only |
| Attention Type | Bidirectional | Causal |
| Previous Token Attention | Yes | Yes |
| Future Token Attention | Yes | No |
| Number of Layers | 12 | 12 |
| Heads per Layer | 12 | 12 |
| Attention Matrix Pattern | Bidirectional | Lower triangular |
| Main Purpose | Language Understanding | Text Generation |

## 7. Results and Observations

- Real attention weights were successfully extracted from BERT and GPT-2.
- BERT demonstrated bidirectional attention.
- GPT-2 demonstrated causal attention.
- All 12 attention heads of GPT-2 Layer 5 were successfully visualized.
- Different attention heads displayed different attention patterns.
- Individual attention relationships were successfully identified.
- The attention weights for each token summed to approximately 1.

## 8. Generated Files

- `bert_attention.py` – BERT attention visualization
- `gpt2_attention.py` – GPT-2 attention visualization
- `attentionheads.py` – Multiple attention heads visualization and analysis
- `requirements.txt` – Required Python libraries
- `output.md` – Experiment results and summary

## 9. Conclusion

The experiment successfully extracted and visualized real attention weights from pretrained BERT and GPT-2 models. It demonstrated the difference between bidirectional and causal attention, visualized multiple attention heads, and verified attention weight normalization. This experiment helped in understanding how Transformer models attend to different tokens in an input sentence.
