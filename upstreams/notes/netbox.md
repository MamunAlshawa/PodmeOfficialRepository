# NetBox

Podme creates the NetBox database in the shared PostgreSQL service and gives it
a user on the shared Redis service. Migrations and the superuser are applied on
first start.

- **Admin user:** `admin`
- **Admin email:** `admin@example.com`
- **Admin password:** open **Credentials** for NetBox.
