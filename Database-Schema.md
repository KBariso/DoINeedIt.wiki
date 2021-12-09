## Users
| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| full_name      | STRING(100)   | NOT NULL         |
| email          | STRING(255)   | NOT NULL, UNIQUE |
| username       | STRING(50)    | NOT NULL, UNIQUE |
| hashedPassword | STRING.BINARY | NOT NULL         |