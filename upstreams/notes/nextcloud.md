# Nextcloud

Podme connects Nextcloud to the shared MariaDB service and runs the first-run
install inside the container, so there is no setup wizard to complete.

- **Admin user:** `admin` (pass `--env NEXTCLOUD_ADMIN_USER=owner` to install to change it)
- **Admin password:** open **Credentials** for Nextcloud.
- **Access:** the app domain through the proxy.
