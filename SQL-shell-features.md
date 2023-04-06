Switch to the SQL mode should behave reasonably and similar to that we expect in other database cli shells:

1. syntax highlighting of SQL grammar;
2. Tabulated output for executed queries, i.e. (from [pgcli](https://github.com/dbcli/pgcli))

![image](https://user-images.githubusercontent.com/4956130/230347332-71ca092b-e12f-47ec-ae3f-c7369d589ba8.png)

> it looks like `box.fselect` but is more flexible.


## Known database CLI utilities

There are plenty of good examples (to borrow some ideas from):

1. pgcli - A REPL for Postgres https://github.com/dbcli/pgcli (Python)

2. mycli - MySQL REPL https://github.com/dbcli/mycli (Python)

3. litecli - SQLite CLI https://github.com/dbcli/litecli (Python)

4. mssql-cli - Microsoft SQL-Server CLI https://github.com/dbcli/mssql-cli (Python)

5. clickhouse-cli - Clickhouse client https://github.com/hatarist/clickhouse-cli (Python)
