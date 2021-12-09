## Users
| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| full_name      | STRING(100)   | NOT NULL         |
| email          | STRING(255)   | NOT NULL, UNIQUE |
| username       | STRING(50)    | NOT NULL, UNIQUE |
| hashedPassword | STRING.BINARY | NOT NULL         |

## Categories
| Column Name | Datatype    | Constraints  |
|-------------|-------------|--------------|
| id          | INTEGER     | PK, NOT NULL |
| name        | STRING(100) | NOT NULL     |

## Wishlists
| Column Name | Datatype    | Constraints  |
|-------------|-------------|--------------|
| id          | INTEGER     | PK, NOT NULL |
| name        | STRING(100) | NOT NULL     |
| isPublic    | BOOLEAN     | NOT NULL     |
| userId      | INTEGER     | NOT NULL     |
| description | TEXT        |              |

- **userId** references **users** table