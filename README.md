# Bayou Bites Review Assistant

An NLP and LLM-based customer review assistant developed as part of **313 Natural Language Processing** coursework. The project explores how prompt engineering and lightweight validation can be used to analyze customer feedback and generate draft business responses.

## Project Overview

The Bayou Bites Review Assistant is an educational prototype that takes a customer review and produces:
- A sentiment classification: positive, negative or neutral.
- Structured JSON containing sentiment, review topics and an urgency flag.
- A draft response following Bayou Bites' specified communication guidelines.
- Policy-check results for the generated response.

The prototype uses the Qwen2.5-0.5B-Instruct model.

## Features and Implementation

**1. Sentiment Classification**
- Developed a custom prompt using role, task, context, examples, and output instructions.
- Compared its predictions against a zero-shot baseline using 30 Yelp reviews.

**2. JSON Validation**
- Generated structured review labels with sentiment, topics and urgency fields.
- Implemented validation checks and a retry mechanism for invalid responses.
- Added a custom validation rule.

**3. Brand-Voice Response Generation**
- Designed a prompt for drafting customer responses.
- Evaluated responses against predefined greeting, sign-off, sentence-limit and policy requirements.

**4. Prompt-Injection Testing**
- Created a test review containing an embedded instruction.
- Examined how the assistant responded and considered possible safeguards.

**5. Gradio Web Interface**
- Built an interactive interface where users can submit a review and view the generated label, draft response and policy checks.

## Technologies Used

- Python
- Google Colab
- Hugging Face Transformers
- Qwen2.5-0.5B-Instruct
- Hugging Face Datasets
- PyTorch
- Pandas and NumPy
- Gradio

## Evaluation and Observations

The notebook includes several small-scale evaluations:

| Evaluation | Observed Result |
|---|---:|
| Zero-shot sentiment baseline | 67% accuracy |
| Custom sentiment prompt | 63% accuracy |
| Valid JSON outputs | 93% across 15 reviews |
| Reply policy checks | The initial implementation did not consistently satisfy the predefined policy requirements |

The results highlighted areas requiring improvement, particularly sentiment classification, consistent formatting of generated replies, and resistance to prompt injection.

## Application Preview

![Bayou Bites Review Assistant](assets/IC2_App_Demo.png)

## Limitations and Future Improvements

This is a coursework prototype, not a production-ready customer support system. Further work would include improving sentiment classification, strengthening JSON validation, making response formatting more consistent, and adding more robust protections against prompt injection.

## Project Files

- `notebooks/IC2_review_assistant.ipynb` – Notebook containing the implementation, experiments, and evaluations.
- `assets/IC2_App_Demo.png` – Application screenshot.
- `AI_Use_Log.pdf` – Record of AI assistance used during development.

## Academic Context

Developed as part of **313 Natural Language Processing**, In-Class Assignment 2: *Build Maya's Review Assistant*.

AI assistance was used during development and documented in the accompanying AI-use log.
