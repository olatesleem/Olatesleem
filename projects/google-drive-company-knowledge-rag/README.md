# Google Drive Company Knowledge RAG Chatbot

An n8n workflow that turns documents stored in a dedicated Google Drive folder into a searchable knowledge base. Employees can ask questions through an n8n chat interface, and the AI retrieves relevant document content before answering.

## What it does

- Watches a selected Google Drive folder for newly created and updated files.
- Downloads changed files and processes their content.
- Splits documents into chunks and creates Gemini embeddings.
- Stores vectors in Pinecone.
- Provides a chat interface backed by an AI Agent and vector-store retrieval.
- Uses conversation memory to support follow-up questions.

## Stack

- n8n
- Google Drive OAuth2
- Google Gemini chat model and embeddings
- Pinecone vector database
- n8n LangChain nodes

## Workflow architecture

**Ingestion:** Google Drive triggers → download file → document loader → recursive text splitter → Gemini embeddings → Pinecone.

**Question answering:** Chat trigger → AI Agent → vector-store tool → Pinecone retrieval with Gemini embeddings and chat model → response.

## Setup

1. Import `workflow.json` into your n8n instance.
2. Add your own Google Drive OAuth2 credentials to both trigger nodes and the download node.
3. Replace the placeholder folder ID in both triggers with the ID of your dedicated Drive folder.
4. Add your own Google Gemini credentials to the chat model and embedding nodes.
5. Add your own Pinecone credentials to both vector-store nodes.
6. Create a Pinecone index named `company-documents`. Confirm its vector dimensions and metric are compatible with the selected embedding model.
7. Check that the Gemini model names and node versions are supported by your n8n installation.
8. Test with non-sensitive sample files, verify retrieval and answers, and only then enable the workflow.

## Security notes

- Credentials and account identifiers are not included in this export.
- Do not commit API keys, OAuth tokens, customer documents, or private Drive identifiers.
- Documents are sent to the configured Google Gemini and Pinecone services. Review data-handling terms and obtain the document owner's approval before processing confidential or personal information.
- The workflow is exported inactive and has not been represented as tested against a live integration environment.

## Attribution and scope

This portfolio project is an adapted implementation of the n8n community template **“RAG chatbot for company documents using Google Drive and Gemini”** by **Mihai Farcas** (workflow 2753).

Original: https://n8n.io/workflows/2753-rag-chatbot-for-company-documents-using-google-drive-and-gemini/

The adaptation removes template-specific credential references and folder identifiers, changes the assistant instructions and vector index configuration, and adds project documentation and setup guidance. The original template author is credited; this portfolio entry does not claim the underlying RAG pattern or original template as wholly original work.

## Current status

**Documented and prepared for configuration.** Live credentials, model compatibility, ingestion, retrieval quality, and end-to-end execution still need to be configured and tested.
