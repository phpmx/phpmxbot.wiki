DataBase migrations are handled with [Flyway](https://flywaydb.org/documentation/), and are run automatically the first time `./bootstrap.sh` is run. After that, when there are pending DB changes migrations can be run using the `./migrate.sh` script.

Migration scripts are stored in `db/sql` and follow Flyway's [default naming conventions](https://flywaydb.org/documentation/v6/migrations#naming).