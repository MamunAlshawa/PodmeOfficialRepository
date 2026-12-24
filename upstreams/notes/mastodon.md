# Mastodon

Podme creates the Mastodon database in the shared PostgreSQL service, gives it
a user and a dedicated logical database plus timeline Pub/Sub permissions in
the shared Valkey service, and generates the Rails secrets the container needs
to start.
