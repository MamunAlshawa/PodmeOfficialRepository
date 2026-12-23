# Immich

Podme runs Immich with its hidden machine-learning helper, the shared
PostgreSQL service (with pgvector extensions provisioned by Podme), and the
shared Valkey service. Uploads and cache live in Podme volumes.

- **First visit:** create the admin account in the Immich web UI.
- **Memory:** Immich recommends at least 6 GB RAM (4 GB with machine learning
  disabled).
