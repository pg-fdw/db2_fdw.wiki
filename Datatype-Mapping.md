### db2_fdw maps DB2 data types to PG data types

| DB2 DATA TYPE                 | SQL DATA TYPE      | PG DATA TYPE |
|-------------------------------|--------------------|--------------|
| VARCHAR                       | SQL_VARCHAR        |              |
| LONG VARCHAR && CODEPAGE != 0 | SQL_LONGVARCHAR    |              |
| LONG VARCHAR && CODEPAGE == 0 | SQL_LONGVARBINARY  |              |
| CHARACTER                     | SQL_CHAR           |              |
| BINARY                        | SQL_BINARY         |              |
| VARBINARY                     | SQL_VARBINARY      |              |
| SMALLINT                      | SQL_SMALLINT       |              |
| INTEGER                       | SQL_INTEGER        |              |
| BIGINT                        | SQL_BIGINT         |              |
| DATE                          | SQL_TYPE_DATE      |              |
| TIMESTAMP                     | SQL_TYPE_TIMESTAMP |              |
| TIME                          | SQL_TYPE_TIME      |              |
| XML                           | SQL_XML            |              |
| BLOB                          | SQL_BLOB           |              |
| CLOB                          | SQL_CLOB           |              |
| DECIMAL                       | SQL_DECIMAL        |              |
| GRAPHIC                       | SQL_GRAPHIC        |              |
| VARGRAPHIC                    | SQL_VARGRAPHIC     |              |
| DECFLOAT                      | SQL_DECFLOAT       |              |
| DOUBLE                        | SQL_DOUBLE         |              |
| REAL                          | SQL_REAL           |              |
| FLOAT                         | SQL_FLOAT          |              |
| BOOLEAN                       | SQL_BOOLEAN        |              |