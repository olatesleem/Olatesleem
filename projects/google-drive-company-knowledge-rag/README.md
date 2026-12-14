# Company Knowledge Assistant

A document-grounded knowledge assistant built with n8n. It indexes approved files from Google Drive, retrieves relevant passages from a vector database, and returns answers grounded in those passages.

## Design

This implementation is split into two independently deployable workflows:

1. **Document ingestion** — detects new files in a designated Google Drive folder, downloads and extracts text, creates overlapping chunks, generates embeddings, and stores records in Pinecone.
2. **Knowledge query API** — accepts a question through a webhook, embeds the question, retrieves the closest passages, sends the evidence to Gemini, and returns a structured answer.

## Components

- n8n for orchestration
- Google Drive for the source document repository
- Google Gemini Embedding API for document and query vectors
- Pinecone for vector storage and similarity search
- Google Gemini generation API for evidence-grounded responses

## Repository files

- `document-ingestion.json` — workflow for indexing new Google Drive files.
- `knowledge-chat-api.json` — webhook workflow for question answering.

## Configuration

Set these environment variables in the n8n runtime:

- `GEMINI_API_KEY` — Google AI API key.
- `PINECONE_API_KEY` — Pinecone API key.
- `PINECONE_INDEX_HOST` — HTTPS host for the target Pinecone index, without a trailing slash.

Also configure a Google Drive OAuth2 credential on the trigger and download nodes, and select the same restricted folder in the trigger.

Create a Pinecone index compatible with the dimensions returned by the selected Gemini embedding model. The ingestion and query workflows must use the same index and namespace (`company-knowledge`). Confirm the model names, API request formats, and n8n node versions against the services available in your environment before production use.

## Deploy and test

1. Import both JSON files into n8n.
2. Configure the Google Drive credential and folder selection.
3. Configure the three environment variables and restart n8n if required.
4. Test ingestion with a small, non-sensitive text document.
5. Confirm vectors appear in the `company-knowledge` namespace.
6. Activate the ingestion workflow.
7. Activate the query workflow and send a POST request to its production webhook URL with JSON such as:

```json
{ "question": "What does the employee handbook say about annual leave?" }
```

The response contains an `answer`, a grounding label, and a generation timestamp.

## Reliability and security

- Both workflows are exported inactive.
- Credentials are supplied through runtime configuration, not embedded in the exported files.
- Use a dedicated Drive folder and grant only the access required.
- Review data-handling terms before sending confidential or personal documents to external AI and vector services.
- The example uses a basic file-created trigger. If existing files must be indexed, run a separate initial backfill or adjust the trigger strategy.
- Re-index or delete stale vectors when source documents are replaced or removed. The current example does not implement automatic deletion or deduplication across changed files.
- Validate file types and size limits, add retries and error handling, and test retrieval quality before production deployment.

## Current status

**Implementation prepared; integration testing remains.** The workflows require credentials, environment configuration, service compatibility checks, and end-to-end testing in a live n8n instance.
