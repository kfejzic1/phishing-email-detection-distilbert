# Phishing Email Detection Model

## 1. Overview

This repository contains a **captured, offline version** of the `cybersectony/phishing-email-detection-distilbert_v2.4.1` model. It has been saved locally to ensure the stability, reproducibility, and availability of the **AI and Cybersecurity** course material, protecting it against upstream changes or deletion.

The model is based on **DistilBERT** and has been fine-tuned for the multilabel classification of emails and URLs, categorizing them as safe or potentially phishing.

### Directory Structure

* **`README.md`**: This file (Documentation).
* **`model/`**: Directory containing the model weights (`model.safetensors`), configuration (`config.json`), and tokenizer files. **Do not rename or modify the files inside this directory.**

## 2. License & Attribution

**Original Author:** [CyberSecTony (Tony Kiplagat Cheptoo)](https://huggingface.co/cybersectony)

**Original Repository:** [cybersectony/phishing-email-detection-distilbert_v2.4.1](https://huggingface.co/cybersectony/phishing-email-detection-distilbert_v2.4.1)

**License:** **Apache 2.0**

> Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0).

*This local redistribution is provided under the terms of the Apache 2.0 license, which permits commercial use, modification, and distribution provided the original license and copyright notice are preserved.*

## 3. Installation

To use this model, you need a Python environment with `transformers` and `torch` installed.

```bash
pip install transformers torch

```

## 4. Usage Guide (How to Load)

Since the model files are stored locally in the `model/` directory, you must point the `transformers` library to **that folder path** rather than the Hugging Face Hub ID.

### Option A: Using the Pipeline (Recommended for this Course)

The `pipeline` is the easiest way to run predictions.

```python
from transformers import pipeline

# Point strictly to the local 'model' folder
local_model_path = "./model" 

# Load the model and tokenizer from the local folder
phishing_detector = pipeline(
    "text-classification",
    model=local_model_path,
    tokenizer=local_model_path 
)

# Test the model
email_text = "Urgent: Click this link to update your salary details immediately."
result = phishing_detector(email_text)

print(f"Prediction: {result}")

```

### Option B: Advanced Loading (Logits & Probabilities)

Use this if you need to extract specific confidence scores for the exercise analysis.

```python
import torch
from transformers import AutoTokenizer, AutoModelForSequenceClassification

# 1. Load from local directory
local_path = "./model"
tokenizer = AutoTokenizer.from_pretrained(local_path)
model = AutoModelForSequenceClassification.from_pretrained(local_path)

def analyze_email(text):
    inputs = tokenizer(text, return_tensors="pt", truncation=True, max_length=512)
    
    with torch.no_grad():
        outputs = model(**inputs)
        probs = torch.nn.functional.softmax(outputs.logits, dim=-1)
        
    # Map probabilities to labels (Order based on config.json)
    labels = ["Legitimate Email", "Phishing URL", "Legitimate URL", "Phishing URL (Alt)"]
    scores = {labels[i]: probs[0][i].item() for i in range(len(labels))}
    
    return scores

# 2. Run Analysis
scores = analyze_email("Click here to claim your prize!")
print(scores)

```

## 5. Model Specifications

* **Base Architecture:** DistilBERT (`distilbert-base-uncased`)
* **Task:** Multilabel Classification
* **Fine-tuning Framework:** Hugging Face Trainer API
* **Training Duration:** 3 epochs

### Performance Metrics (From Original Training)

* **Accuracy:** 99.58%
* **F1-score:** 99.579%
* **Precision:** 99.583%
* **Recall:** 99.58%

## 6. Dataset Details

The model was trained on a custom dataset of emails and URLs labeled as legitimate or phishing. The dataset includes samples aimed at distinguishing subtle social engineering traits from normal communication.

## 7. Troubleshooting

* **`OSError: Can't load tokenizer...`**: This error usually means the Python script cannot find the `model/` folder. Ensure you are running your script/notebook from the **root** of this repository.
* *Fix in Colab:* Run `!ls` to check if you see the `model` folder. If not, use `%cd` to navigate to the correct directory.


* **`RuntimeError: CUDA out of memory`**: If you are running this alongside a large LLM (like Mistral-7B) on the free tier, you may run out of VRAM.
* *Fix:* Move this detection model to the CPU by adding `.to('cpu')` after loading the model object.