# NetBox

Podme creates the NetBox database in the shared PostgreSQL service and gives it
a user with two logical databases (tasks and cache) in the shared Valkey
service. Migrations and the superuser are applied on first start. If an older
NetBox install migrated from Redis, remove its saved
`/config/configuration.py` before reinstalling so it is regenerated with the
new Valkey settings.

- **Admin user:** `admin`
- **Admin email:** `admin@example.com`
- **Admin password:** open **Credentials** for NetBox.
