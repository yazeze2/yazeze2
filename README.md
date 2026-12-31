# Yohannes Azeze

**Senior Data Scientist · Applied AI and Machine Learning Systems**

[Portfolio](https://yazeze2.github.io/) · [GitHub @yazeze2](https://github.com/yazeze2) · [LinkedIn](https://www.linkedin.com/in/yohannes-azeze-9184a070/)

I build machine learning systems for healthcare risk modeling and fraud analytics. My work on provider risk helps healthcare teams decide which cases to review first when screening for fraud, waste and abuse.

I also work on large language models and retrieval-augmented generation (RAG). I’m interested in how to check the evidence behind an answer and how much latency that check adds.

## Selected projects

### [Finding near-duplicate photos with CLIP](https://github.com/yazeze2/image-dedupe-embeddings-based)

Two photos from the same burst can look alike even when their files differ. I use CLIP image embeddings and cosine similarity to group visually related photos by month. In a 22-photo example, the tool found three groups and moved four files for review.

[Try the three-photo example](https://github.com/yazeze2/image-dedupe-embeddings-based#how-three-photos-become-one-group) · [Read the Python pipeline](https://github.com/yazeze2/image-dedupe-embeddings-based/blob/main/src/deduper.py)

### [Medicare Chat Assistant](https://github.com/yazeze2/medicare-chat-assistant) · In progress

I tested local language model inference on a workstation with 4 GB of GPU memory. In one CPU run, a quantized Llama 3 8B model generated a response in about 25 seconds using llama.cpp. The next step is to test whether retrieved policy passages support the answers.

[Compare the recorded timings](https://github.com/yazeze2/medicare-chat-assistant#what-ran) · [Inspect the notebook](https://github.com/yazeze2/medicare-chat-assistant/blob/main/notebooks/01_initial_inference_latency_test.ipynb)

### [ECG signal denoising with LMS and NLMS adaptive filters](https://github.com/yazeze2/ecg-denoising-lms-nlms)

My original MATLAB study examined how adaptive filters remove interference from an ECG. I revisited the comparison with a Python experiment that gives both filters the same synthetic signal and noise reference.

[Run the comparison](https://github.com/yazeze2/ecg-denoising-lms-nlms#try-both-filters-on-the-same-signal) · [Original 2019 commits](https://github.com/yazeze2/ecg-denoising-lms-nlms/commits/original-2019/) · [Project history](https://github.com/yazeze2/ecg-denoising-lms-nlms/blob/main/HISTORY.md)

## How I evaluate models

For risk models, I measure how many relevant cases a team finds within its review budget. For retrieval systems, I check whether the right passage appears near the top and whether it supports the answer. I weigh those results against latency, cost and reviewer workload.

**Tools** · Python, SQL, scikit-learn, PyTorch, Hugging Face, SHAP and MLflow

[Browse my academic archive](https://github.com/yazeze2/old_projects) for earlier work on computer vision, Kalman filtering, time series and machine learning.
