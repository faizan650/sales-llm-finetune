Sales Consultant LLM Fine-Tuning (Llama 3.2 + Unsloth)

Project Overview

This project fine-tunes the Llama 3.2 3B Instruct model using the Unsloth framework on a custom sales consultant dataset (sales_consultant_dataset_1000.json).
The goal is to create a specialized chatbot that provides intelligent and context-aware sales advice.

Features

1) Fine-tunes Llama 3.2 3B using Unsloth for speed and low VRAM usage.

2) Uses LoRA adapters for efficient training.

3) Converts the model to GGUF format for use with Ollama or llama.cpp.

4) Ready-to-run in Google Colab.


Tech Stack

Model: Llama 3.2 3B Instruct

Framework: Unsloth

Libraries: Transformers, TRL, PEFT, Accelerate, BitsandBytes

Dataset: sales_consultant_dataset_1000.json

Output Format: GGUF (.gguf) for local inference


Setup & Training (Colab)

Open the notebook sales_consultant_finetune.ipynb in Google Colab.

Run all cells in order.

The fine-tuned model will be exported as:
gguf_model/Llama-3.2-3B-Instruct.Q4_K_M.gguf


Example prompt
User: How can I increase my monthly electronics sales?
Assistant: You can start by analyzing your conversion funnel...

Export & Run in Ollama

After fine-tuning:

Copy .gguf and Modelfile to a local folder.

Run:

ollama create sales-consultant -f Modelfile
ollama run sales-consultant

Repository Structure
sales-llm-finetune/
│
├── sales_consultant_finetune.ipynb      # Main fine-tuning notebook
├── sales_consultant_dataset_1000.json   # Training dataset
├── gguf_model/                          # Output GGUF model
└── README.md

👨‍💻 Author

Mohammed Faizan Farooqui
AI Engineer | Sales Forecasting & LLM Fine-tuning Enthusiast