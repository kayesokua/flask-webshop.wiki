## Migration

`flask db init --directory application/migrations`: This creates the directory structure required for Alembic, the migration tool used by Flask-Migrate, in the specified directory.

`flask db migrate --directory application/migrations`: This generates a new migration script by comparing the current state of the database with the model definitions. The resulting script is saved in the versions subdirectory of the specified directory.

`flask db stamp head --directory application/migrations`: This sets the current revision in the database to the most recent revision. This is required to avoid issues when upgrading the database schema later.

`flask db upgrade --directory application/migrations`: This applies the changes defined in the migration script(s) to the database. It upgrades the database schema to match the latest version defined in the migration scripts.