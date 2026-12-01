# RUSHD AI

**An Offline-First Educational AI Desktop Application for Students and Teachers**

RUSHD AI is a completely offline, locally hosted educational assistant built for students and teachers. Powered by quantized local Small Language Models (`Qwen 2.5` via Ollama) and an embedded `FAISS` vector store for Retrieval-Augmented Generation (RAG), RUSHD AI runs entirely on your local machine—requiring zero cloud API keys, internet connectivity, or recurring subscription costs.

---

## Key Features

### For Students
* **Smart Summaries:** Condense lengthy lecture notes, textbooks, and PDFs into structured study guides.
* **Automated Flashcards:** Generate active-recall flashcard decks directly from course materials.
* **Practice Quizzes:** Create custom multiple-choice and short-answer assessments to test comprehension.
* **Equation & Formula Extraction:** Parse, explain, and organize mathematical and engineering equations from technical documents.
* **Global Semantic Search:** Search across local study materials and document repositories using dense vector embeddings indexed in `FAISS`.

### For Teachers & Faculty
* **OBE Exam & Rubric Generator:** Generate Outcome-Based Education (OBE) exam papers aligned with specific Course Learning Outcomes (CLOs), complete with grading rubrics.
* **Academic Knowledge Assistant (DCSE ChatBot):** Query department curricula, policies, and course resources locally without sending sensitive institutional documents to external servers.

---

## How It Works

* **100% Local Execution:** All document indexing, vector search, and AI text generation happen directly on your PC. Your files never leave your computer.
* **Zero-Config Setup:** The standalone Windows installer automatically installs **Ollama** and configures the required local language model (`Qwen 2.5`), eliminating manual command-line setup.
* **RAG Architecture:** Uses an embedded `FAISS` vector index and local SQLite chunk storage paired with `Sentence-Transformers` / `BAAI/bge-base-en-v1.5` embeddings for grounded, accurate answers.

---

## System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 (64-bit, 22H2 or newer) / Windows 11 | Windows 11 (64-bit) |
| **Processor** | Multi-core x86_64 CPU (AVX2 support) | AMD Ryzen 5 / Intel Core i5 or newer |
| **RAM** | 8 GB | 16 GB+ |
| **Storage** | 6 GB free disk space (for app, Ollama, and model) | 10 GB+ SSD |
| **GPU** | Integrated Graphics (CPU inference supported) | NVIDIA or AMD Radeon GPU |

---

## Installation Guide

1. Navigate to the [**Releases**](../../releases) page of this repository.
2. Download the latest `RUSHD-AI-Setup.zip` archive from the **Assets** section.
3. Extract the `.zip` folder to a directory on your computer.
4. Run the installer (`.exe`) and follow the setup wizard.
   * *Note: The installer automatically installs Ollama and configures the required local AI model during setup.*
5. Once installation finishes, launch **RUSHD AI** from your Desktop or Start Menu. No internet connection is required to use the application.

---

## Troubleshooting

* **Windows SmartScreen warning:** Because this is an independent release, Windows Defender SmartScreen may display a prompt on first launch. Click **More info** $\rightarrow$ **Run anyway**.
* **First-time startup delay:** On initial launch, loading the local model into RAM may take 10–30 seconds depending on your storage speed. Subsequent responses will be much faster.
* **Slow generation speed:** Close memory-heavy applications (such as web browsers with many open tabs) to free up RAM for local inference.

---

## Developers

Developed at the **Department of Computer Systems Engineering (DCSE), University of Engineering and Technology (UET) Peshawar**:

* **Ahsan Raza** ([LinkedIn](https://www.linkedin.com/in/ahsanraza56/))
* **M. Saad Amjad**
* **Hassan Zaib**

---

## License

Copyright (c) 2026 Ahsan Raza, M. Saad Amjad, and Hassan Zaib. See the `LICENSE` file for terms of use.