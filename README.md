# # News Topic Classifier Using BERT

## Task Objective

The objective of this project is to build a News Topic Classifier using the **BERT (Bidirectional Encoder Representations from Transformers)** model. The model is fine-tuned on the AG News dataset to automatically classify news articles into one of four categories: **World, Sports, Business,** and **Science/Technology**. The trained model is evaluated using **Accuracy** and **F1-score** and deployed with **Gradio** for real-time predictions.

---

## Dataset Used

**Dataset:** AG News Classification Dataset

The dataset contains **120,000 training samples** and **7,600 testing samples**.

### Features

* **Title:** News headline
* **Description:** Short description of the news article
* **Class Index:** News category label

During preprocessing:

* The **Title** and **Description** columns were combined into a single **text** column.
* The **Class Index** column was renamed to **label**.
* Labels were converted from **1–4** to **0–3** for compatibility with BERT.

### News Categories

| Label | Category           |
| ----: | ------------------ |
|     0 | World              |
|     1 | Sports             |
|     2 | Business           |
|     3 | Science/Technology |

---

## Model Applied

* **Pre-trained Model:** `bert-base-uncased`
* **Framework:** Hugging Face Transformers
* **Tokenizer:** BERT Tokenizer
* **Fine-Tuning:** Hugging Face Trainer API
* **Deployment:** Gradio

---

## Project Workflow

1. Download and prepare the AG News dataset.
2. Combine the Title and Description into a single text field.
3. Tokenize the text using the BERT tokenizer.
4. Fine-tune the pre-trained BERT model.
5. Evaluate the model using Accuracy and F1-score.
6. Save the trained model.
7. Deploy the model using Gradio for live news classification.

---

## Evaluation Metrics

The model performance was evaluated using:

* **Accuracy**
* **Weighted F1-score**

These metrics measure the classification performance on the test dataset.

---

## Key Results and Findings

* Successfully fine-tuned the **bert-base-uncased** model for news topic classification.
* Achieved strong classification performance using transfer learning.
* Correctly classified news articles into four categories:

  * World
  * Sports
  * Business
  * Science/Technology
* Demonstrated the effectiveness of transformer-based models for NLP text classification.
* Built a lightweight Gradio interface that enables users to classify news headlines in real time.

---

## Technologies Used

* Python
* Google Colab
* Pandas
* Hugging Face Transformers
* Hugging Face Datasets
* Evaluate
* PyTorch
* Gradio

---

## Skills Gained

* Natural Language Processing (NLP)
* Transformer Models (BERT)
* Transfer Learning and Fine-Tuning
* Text Tokenization and Preprocessing
* Model Evaluation (Accuracy and F1-score)
* Lightweight Model Deployment using Gradio
