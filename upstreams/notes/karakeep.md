# Karakeep

Podme runs Karakeep with its hidden headless Chrome helper and the shared
Meilisearch service. Karakeep keeps its SQLite database and assets in
`podme-karakeep-data`.

- **First visit:** create the admin account in the Karakeep web UI.
- **AI features:** optional OpenAI or Ollama settings are configured in the
  web UI; no API key is required to start.
- **Search:** full-text search uses the shared Meilisearch index. The optional
  vector store is disabled because a per-app index-scoped Meilisearch key
  cannot call the global `/version` endpoint.
