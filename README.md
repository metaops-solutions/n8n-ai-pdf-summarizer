# n8n PDF Summarizer with S3 and Local AI

This project provides an automated workflow for summarizing PDF documents using n8n, MinIO for S3-compatible storage, Docling for document conversion, and a local AI model via Ollama.

## Overview

The core functionality is an n8n workflow that is automatically triggered when a new PDF file is uploaded to a specific S3 bucket. The workflow then processes the PDF, generates a summary, and uploads the summary as a Markdown file to a different S3 bucket.

## Attribution

This project is based on the [n8n AI PDF Summarizer](https://n8n.io/tools/ai-pdf-summarizer/), but with the following modifications:

- The trigger is based on an S3 bucket.
- It uses Docling to parse the PDF, which includes OCR support.
- It uses a local LLM using Ollama.

## How It Works

The process is orchestrated by the n8n workflow defined in `pdf-summarizer-s3.yaml`:

1.  **Trigger**: A webhook is triggered by a MinIO notification when a new file is uploaded to the `pdf` bucket.
2.  **Download PDF**: The workflow downloads the PDF file from the S3 bucket.
3.  **File Validation**: It checks if the file size is within a valid limit (under 10MB). If not, it returns an error.
4.  **PDF to Markdown Conversion**: The PDF is sent to the **Docling** service, which converts the document into Markdown format.
5.  **Summarization**: The Markdown content is passed to a local AI model (**Mistral-Nemo**) running via Ollama. The model is prompted to break down the document into distinct topics and provide a detailed summary for each.
6.  **Format Output**: The AI-generated JSON output is formatted into a clean, readable Markdown file.
7.  **Upload Summary**: The final Markdown summary is uploaded to the `pdf-processed` bucket in MinIO.

## AI Prompting and Data Structure

The summarization is handled by the `@n8n/n8n-nodes-langchain.informationExtractor` node, which uses a specific prompt and a JSON schema to structure the output from the AI model.

### System Prompt

The AI model is guided by the following system prompt to ensure it understands its role and the desired output format:

```
You are a note-taking agent helping the user to summarise this PDF in note form. Breakdown the document into distinct topics and provide a 3 paragraph summary of each topic discussed in the document.

IMPORTANT: You must only respond with the raw JSON array that adheres to the provided schema. Do not include markdown code fences, introductory text, or any other explanations
```

### JSON Output Schema

The model is required to return a JSON array that conforms to the following structure. This ensures the data is consistent and can be reliably processed by subsequent nodes in the workflow.

```json
{
  "type": "array",
  "items": {
    "type": "object",
     "properties": {
       "topic": { "type": "string" },
       "insights": {
         "type": "array",
         "items": {
           "type": "object",
           "properties": {
             "title": { "type": "string" },
             "body": { "type": "string" }
           }
         }
       }
     }
  }
}
```

## Components

The entire environment is managed via Docker Compose (`docker-compose.yaml`) and consists of three main services:

-   **n8n**: The workflow automation engine that runs the main summarization process.
-   **MinIO**: An S3-compatible object storage service used to store the source PDFs and the final summaries. It is configured to send webhook notifications on file uploads.
-   **Docling**: A document conversion service that handles the transformation of PDF files into Markdown for the AI to process.

## Getting Started

### Prerequisites

-   Docker and Docker Compose installed.
-   An Ollama instance running with the `mistral-nemo:12b` model available.

### Installation

1.  Clone the repository.
2.  Ensure your local Ollama service is running.
3.  Start the services:
    ```bash
    docker-compose up -d
    ```

### Configure MinIO Webhook

To trigger the n8n workflow automatically, you need to configure MinIO to send a webhook notification when a `.pdf` file is uploaded. This is done using the MinIO Client (`mc`).

1.  **Install `mc`**: If you don't have it, install it using Homebrew (for macOS) or by downloading it from the official MinIO website.
    ```bash
    brew install minio/stable/mc
    ```

2.  **Configure Alias**: Set up an alias to connect to your local MinIO container.
    ```bash
    mc alias set local http://localhost:9002 minioadmin minioadmin
    ```

3.  **Add Webhook Event**: Create the event notification on the `pdf` bucket. This command tells MinIO to trigger the `N8NHOOK` service only for `.pdf` files.
    ```bash
    mc event add local/pdf arn:minio:sqs::N8NHOOK:webhook --event put --suffix .pdf
    ```

4.  **Verify (Optional)**: You can list the configured events to ensure it was set up correctly.
    ```bash
    mc event list local/pdf
    ```
    You should see an output showing a filter for `suffix=".pdf"`.

### Usage

1.  **Access MinIO**: Open the MinIO console at `http://localhost:9003`.
2.  **Create Buckets**: If they don't exist, create two buckets:
    -   `pdf` (for source PDFs)
    -   `pdf-summarized` (for output summaries)
3.  **Upload a PDF**: Upload a PDF file to the `pdf` bucket.
4.  **Check the Output**: After a few moments, the workflow will complete, and a Markdown summary file will appear in the `pdf-processed` bucket.
