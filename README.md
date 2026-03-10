# Multi-Language ByT5 Transliteration (Optimized)

A high-performance transliteration system that converts **Hindi, Bengali, and Tamil** scripts into **Romanized English** using a fine-tuned **Google ByT5** model.

The model is optimized using **CTranslate2 with INT8 quantization**, achieving **~98.8% faster inference** and significantly reduced memory footprint.

---

# Live Demo

**Hugging Face Space**

https://huggingface.co/spaces/gijoe719/T5-Transilteration

---

# Features

- Supports **Hindi → Roman English**
- Supports **Bengali → Roman English**
- Supports **Tamil → Roman English**
- **Byte-level modeling** using ByT5 (robust for multilingual scripts)
- **INT8 optimized inference** using CTranslate2
- **83× faster CPU inference**
- **75% smaller model size**

---

# Model Architecture

| Component | Description |
|----------|-------------|
| Base Model | `google/byt5-small` |
| Model Type | Encoder-Decoder (Seq2Seq) |
| Tokenization | Byte-level |
| Task | Transliteration |
| Framework | HuggingFace Transformers |
| Inference Engine | CTranslate2 |
| Quantization | INT8 |

---

# Installation

Make sure you are using **Python 3.10**.

```bash
pip install torch==2.4.1 transformers==4.41.2 sentencepiece
pip install ctranslate2 gradio pandas scikit-learn
```

---

# Training Configuration

The model was fine-tuned using **HuggingFace Seq2SeqTrainer**.

### Hyperparameters

```json
{
  "model": "google/byt5-small",
  "task": "transliteration",
  "trainer": "Seq2SeqTrainer",
  "training": {
    "batch_size_per_device": 16,
    "gradient_accumulation_steps": 2,
    "effective_batch_size": 32,
    "learning_rate": 1e-4,
    "epochs": 4,
    "logging_steps": 100,
    "max_grad_norm": 1.0,
    "fp16": false,
    "predict_with_generate": true
  },
  "data_collator": {
    "type": "DataCollatorForSeq2Seq",
    "padding": "longest",
    "label_pad_token_id": -100
  }
}
```

---

# Model Optimization

After training, the model was converted to **CTranslate2 format**.

### Optimization Steps

1. Train model using HuggingFace Transformers
2. Convert PyTorch model → CTranslate2
3. Apply **INT8 quantization**
4. Deploy optimized model for CPU inference

### Benefits

- Reduced model size
- Faster CPU inference
- Lower memory consumption

---

# Benchmark Results

Benchmarks performed on **CPU (HuggingFace Free Tier)**.

| Metric | HF Transformers | CTranslate2 | Improvement |
|------|----------------|-------------|-------------|
| Inference Latency | 11.3104 s | 0.1353 s | **83× Faster** |
| Model Size | ~1.2 GB | ~290 MB | **75% Smaller** |
| Speed Gain | Baseline | Optimized | **98.80% 🚀** |

---

# Example Predictions

| Language | Input | Output |
|--------|------|------|
| Hindi | नमस्ते | Namaste |
| Bengali | কেমন আছো | Kemon acho |
| Tamil | வணக்கம் | Vanakkam |

---

# Model Performance & Metrics

The model was evaluated using both **automated string-matching metrics** and **loss-based convergence tracking**. Despite the inherent variability in English transliteration (e.g., *"Namaste"* vs *"Namastay"*), the model demonstrates strong **phonetic fidelity**.

---

# Training Convergence

- **Minimum Training Loss:** `0.014176`

**Analysis**

The low loss value indicates that the **ByT5-small backbone successfully minimized the cross-entropy** between predictions and ground truth targets.

This level of convergence suggests the model has learned **robust character-level mappings between Indian scripts and Roman transliteration**.

---

# Evaluation Metrics

The model was evaluated on **1,000 test samples** across:

- Hindi
- Bengali
- Tamil

| Metric | Value | Description |
|------|------|-------------|
| **Character Error Rate (CER)** | 0.1709 | On average, **83% of characters** in a word are predicted correctly |
| **Exact Match Accuracy (EM)** | 30.40% | Percentage of predictions that match the reference string exactly |
| **Minimum Training Loss** | 0.014176 | Final cross-entropy loss during training |

---

# Qualitative Error Analysis

The difference between **CER (0.17)** and **Exact Match (30.4%)** is expected in transliteration tasks due to several linguistic factors.

### 1️. Phonetic Equivalence

The model frequently generates **valid phonetic variations**.

Example:

```
entraalae  vs  endrale
```

Both sound nearly identical to a human speaker but are considered **different strings in strict evaluation**.

---

### 2️. Loanword Recognition

The model occasionally identifies **semantic loanwords**.

Example:

```
Input: டான்ஸ்
Model Output: dance
Reference: tens
```

Here the model correctly maps the **phonetic pronunciation to the English word "dance"**, even though the dataset label differs.

---

### 3️. Vowel Length Variations

Many mismatches occur due to **vowel elongation differences** common in Indian transliteration standards.

Examples:

```
aa vs a
ee vs i
oo vs u
```

These variations **preserve pronunciation but reduce exact string matches**.

---

# Final Conclusion

> The model achieved a **training loss of 0.014176**, demonstrating strong convergence during training.
>
> While the **Exact Match accuracy is 30.40%**, the **Character Error Rate of 0.1709** indicates that the model consistently generates **phonetically correct and readable transliterations**.
>
> In several cases, the model even **corrects inconsistencies present in the original dataset**, such as identifying correct English loanwords like *"dance"* and *"diamond"*.

---

# Contributing

Pull requests are welcome. For major changes, please open an issue first.

---

# License

MIT License

---

# Acknowledgements

- Google Research – ByT5
- HuggingFace Transformers
- CTranslate2
- Gradio