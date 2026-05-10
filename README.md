
# GemmaLearn AI — Offline AI Tutor using Gemma 2B

This project implements an offline AI tutor using Google's Gemma 2B model within a Google Colab environment. It leverages a Retrieval-Augmented Generation (RAG) pipeline to provide context-aware answers from user-provided PDF documents.

## Features

-   **Gemma 2B Integration**: Utilizes the Gemma 2B instruction-tuned model for text generation.
-   **Hugging Face & Google AI Studio API**: Secure integration for model access and potentially other AI services.
-   **RAG Pipeline**: Combines a retrieval system with the language model for enhanced question answering.
-   **PDF Document Processing**: Extracts text from PDF files to create a knowledge base.
-   **FAISS Vector Database**: Efficiently stores and retrieves document embeddings for context retrieval.
-   **Streamlit Application**: Provides a user-friendly web interface for interaction.
-   **Prompt Engineering**: Carefully crafted prompts to guide the Gemma model for accurate and helpful responses.

## Architecture Diagram

```mermaid
graph TD
    User[User Interface (Streamlit)] --> Query[Question]
    Query --> RAG_Pipeline
    RAG_Pipeline --> Embed_Query[Embed Query]
    Embed_Query --> FAISS_DB[FAISS Vector DB]
    FAISS_DB --> Retrieved_Context[Retrieve Top-K Context Chunks]
    Retrieved_Context --> Prompt_Builder[Build Prompt with Context]
    Prompt_Builder --> Gemma_Model[Gemma 2B Model]
    Gemma_Model --> Answer[Generated Answer]
    Answer --> User
    PDF_Docs[PDF Documents] --> Text_Extraction[PDF Text Extraction]
    Text_Extraction --> Text_Splitting[Text Splitting]
    Text_Splitting --> Embed_Chunks[Embed Chunks]
    Embed_Chunks --> FAISS_DB
```

## Setup and Installation

1.  **Google Colab**: Open this notebook in Google Colab.
2.  **Install Dependencies**: Run the first code cell to install all required libraries:
    ```bash
    !pip install -q transformers accelerate bitsandbytes sentence-transformers faiss-cpu langchain pypdf streamlit pyngrok google-generativeai langchain-text-splitters
    ```
3.  **Hugging Face Token**:
    *   Obtain a Hugging Face token from [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).
    *   Add it to Colab Secrets (🔑 icon on the left sidebar) as `HF_TOKEN`.
    *   Ensure "Notebook access" is toggled on.
4.  **Google AI Studio API Key (Optional for Gemini integration)**:
    *   Obtain a Google AI Studio API key.
    *   Add it to Colab Secrets as `GOOGLE_API_KEY`.
    *   Ensure "Notebook access" is toggled on.
5.  **Upload PDF**: Upload your `Artificial Intelligence, Machine Learning, and Deep Learning.pdf` file to your Colab environment or update the `pdf_path` variable in the notebook.

## How to Run

1.  **Execute all cells** in the Colab notebook sequentially.
2.  **Run the Streamlit app**: Once all setup and RAG components are loaded, locate the cell that writes `app.py` and the subsequent cell that starts the Streamlit server using `pyngrok`.
    ```python
    # Example for running streamlit (you might need to install pyngrok and configure)
    # !streamlit run app.py &>/content/logs.txt &
    # !lt --port 8501
    ```
    (Note: The actual Streamlit run command might be slightly different based on the notebook's final Streamlit setup.)

## Project Completion

This project provides a functional offline AI tutor. Further enhancements could include:
-   Improved UI/UX for the Streamlit app.
-   Support for multiple document types.
-   Advanced RAG techniques (e.g., re-ranking, query expansion).
-   Evaluation metrics for answer quality.
