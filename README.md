# Yohannes Azeze

**Senior Data Scientist · Applied AI and Machine Learning**

I use machine learning to help healthcare teams prioritize cases for review, with a focus on provider risk and fraud, waste and abuse. I also work on retrieval-augmented generation (RAG) and ways to check the evidence behind an AI answer.

## Selected projects

### [Finding near-duplicate photos with CLIP](https://github.com/yazeze2/image-dedupe-embeddings-based)

Two photos can show the same moment even when their files differ. I use CLIP embeddings and cosine similarity to group visually similar photos within each month. The tool keeps one image per group, moves the others to a separate folder and logs each move for review.

[Explore the Python pipeline](https://github.com/yazeze2/image-dedupe-embeddings-based/blob/main/src/deduper.py)

### [Medicare policy search](https://github.com/yazeze2/medicare-chat-assistant) · In progress

How quickly can a local language model answer a question, and can a reader trace that answer to Medicare policy? I started by measuring inference time with llama.cpp and Transformers. The next step is to evaluate retrieval and check citations against the source text.

[View the inference timing notebook](https://github.com/yazeze2/medicare-chat-assistant/blob/main/notebooks/01_initial_inference_latency_test.ipynb)

## How I evaluate models

For a risk model, I ask how many relevant cases a team can find with the time it has. For a retrieval system, I check whether the passages it finds justify the answer. I weigh those results against review workload, latency and cost.

**Tools** · Python, SQL, scikit-learn, PyTorch, Hugging Face, SHAP and MLflow

**Earlier research** · [ECG signal denoising with LMS and NLMS adaptive filters](https://github.com/yazeze2/ecg-denoising-lms-nlms) · [Original 2019 commits](https://github.com/yazeze2/ecg-denoising-lms-nlms/commits/original-2019/)

[LinkedIn](https://www.linkedin.com/in/yohannes-azeze-9184a070/) · [GitHub @yazeze2](https://github.com/yazeze2)
