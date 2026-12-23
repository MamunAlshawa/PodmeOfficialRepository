# phpMyAdmin

Podme points phpMyAdmin at the shared MariaDB service
(`mariadb:3306` on Podme's network) and creates a `podme_phpmyadmin` database and
user.

- **Login:** use `DB_USERNAME` and `DB_PASSWORD` from **Credentials**.
- **Other databases:** use that app's `DB_USERNAME` and `DB_PASSWORD` from its
  credentials dialog.
- **Root login:** MariaDB root is socket-only inside its container, so root
  cannot sign in over the network.
