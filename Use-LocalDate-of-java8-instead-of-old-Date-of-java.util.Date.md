|            | date       | date + time + tz | date + time            | former solution |
|------------|------------|------------------|------------------------|-----------------|
| MYSQL      | DATE       | TIMESTAMP        | DATETIME               | ~~TIMESTAMP~~   | 
| JAVA       | LocalDate  | ZonedDateTime    | LocalDateTime          | ~~Date~~        |
| Json       | yyyy-MM-dd |                  | yyy-MM-ddT00:00:00.000 | ~~ts (int)~~    |
| Javascript | Date       | Date             | Date                   | ~~Date~~        |
