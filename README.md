# A Unified Response-Level Hallucination Detection Model for Diverse LLM-Generated Responses

A research project focused on detecting hallucinations in Large Language Model (LLM)-generated responses using a fine-tuned BERT classification model.

## Research Information

- **Researcher:** Wasima Sultana
- **Co-researcher:** Sadia Ahmed Chowdhury
- **Research Area:** Natural Language Processing (NLP)
- **Task:** Response-Level Hallucination Detection

## Project Overview

Large Language Models can generate responses that sound convincing but contain incorrect or unsupported information. This project investigates whether a unified BERT-based classification model can identify hallucinations across different response types and datasets.

The model classifies an input response into two categories:

| Label | Classification |
|---|---|
| 0 | Non-Hallucinated |
| 1 | Hallucinated |

## Model Architecture

- **Model:** BERT
- **Base Model:** `bert-base-uncased`
- **Task:** Binary Text Classification
- **Maximum Sequence Length:** 256 tokens
- **Deployment Format:** Quantized ONNX
- **Inference Framework:** Hugging Face Transformers.js

## Datasets

The unified dataset contains data from three sources:

1. **RAGTruth** – Retrieval-Augmented Generation responses.
2. **HaluEval-Dialogue** – Dialogue-based responses.
3. **HaluEval-General** – General LLM-generated responses.

The datasets were combined and preprocessed to create a unified response-level hallucination detection dataset.

## Repository Structure

```text
.
├── model.ipynb
├── README.md
└── other project files
```

- `model.ipynb`: Research notebook containing data preprocessing, model fine-tuning, evaluation, and experiments.

## Model Repository

The fine-tuned model and deployment files are available here:

[View BERT Hallucination Detection Model]([https://huggingface.co/wasimasultana230/bert-hallucination-detector](https://huggingface.co/spaces/wasimasultana230/hallucination-detector))

## Live Application

The model can be tested through the deployed Hugging Face application:

**[Open LLM Hallucination Detector](https://huggingface.co/spaces/wasimasultana230/hallucination-detector)**

### How to Test the Model Using the Application

1. Open the application using the link above.
2. Wait until the BERT model finishes loading and the status indicates that it is ready.
3. Enter an AI-generated response into the input text area.
4. Click **Analyze Response**.
5. Wait for the model to process the response.
6. View the detection result:
   - **Non-Hallucinated:** The model classifies the response as non-hallucinated.
   - **Hallucinated:** The model classifies the response as hallucinated.
7. Check the confidence score displayed with the prediction.

### Example Test Cases

**Test Case 1: Historically Correct Response**

Input:
```text
Charles Babbage is known as the Father of the Computer.
```

Expected classification: Non-Hallucinated.

**Test Case 2: Factually Incorrect Response**

Input:
```text
The capital of France is Berlin.
```

Expected classification: Hallucinated.

**Test Case 3: Another Incorrect Response**

Input:
```text
The Earth is the largest planet in the Solar System.
```

Expected classification: Hallucinated.

*Note: These are illustrative examples, not guaranteed predictions. Actual outputs depend on the model.*

## Technology Stack

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- BERT
- ONNX
- Transformers.js
- HTML, CSS, and JavaScript
- Google Colab
- Hugging Face Spaces
- GitHub

## Research Limitations

This project is an experimental research prototype.

- Predictions are model classifications, not definitive fact verification.
- Confidence scores do not guarantee prediction correctness.
- Performance may vary across datasets, domains, and response types.
- The model may misclassify correct or incorrect responses.

## Future Work

- Improve cross-dataset generalization.
- Evaluate performance on additional datasets.
- Explore more advanced transformer architectures.
- Improve detection reliability across different response types.

## Acknowledgment

We acknowledge the creators and maintainers of the RAGTruth and HaluEval datasets and the Hugging Face ecosystem for supporting this research.

---

**Research Title:** A Unified Response-Level Hallucination Detection Model for Diverse LLM-Generated Responses.

**Researchers:** Wasima Sultana and Sadia Ahmed Chowdhury.
