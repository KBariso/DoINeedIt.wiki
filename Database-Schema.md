![Database Schema](https://files.slack.com/files-pri/T03GU501J-F02PTR7SBKP/screen_shot_2021-12-07_at_6.56.33_pm.png)

## Users
| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| fullName       | STRING(100)   | NOT NULL         |
| email          | STRING(255)   | NOT NULL, UNIQUE |
| username       | STRING(50)    | NOT NULL, UNIQUE |
| hashedPassword | STRING.BINARY | NOT NULL         |

## Wishlists
| Column Name | Datatype    | Constraints  |
|-------------|-------------|--------------|
| id          | INTEGER     | PK, NOT NULL |
| name        | STRING(100) | NOT NULL     |
| isPublic    | BOOLEAN     | NOT NULL     |
| userId      | INTEGER     | NOT NULL, FK |
| description | TEXT        |              |

- `userId` references `Users` table
- `isPublic` has default of `false`

## Comments
| Column Name | Datatype  | Constraints  |
|-------------|-----------|--------------|
| id          | INTEGER   | PK, NOT NULL |
| content     | TEXT      | NOT NULL     |
| createdAt   | TIMESTAMP | NOT NULL     |
| userId      | INTEGER   | NOT NULL, FK |
| wishListId  | INTEGER   | NOT NULL, FK |

- `userId` references `Users` table
- `wishListId` references `WishLists` table

## Categories
| Column Name | Datatype    | Constraints  |
|-------------|-------------|--------------|
| id          | INTEGER     | PK, NOT NULL |
| name        | STRING(100) | NOT NULL     |

## Items
| Column Name | Datatype      | Constraints  |
|-------------|---------------|--------------|
| id          | INTEGER       | PK, NOT NULL |
| name        | STRING(50)    | NOT NULL     |
| price       | NUMERIC(10,2) | NOT NULL     |
| link        | TEXT          |              |
| purchased   | BOOLEAN       | NOT NULL     |
| categoryId  | INTEGER       | NOT NULL, FK |
| wishListId  | INTEGER       | NOT NULL, FK |

- `purchased` has default of `false`
- `categoryId` references `Categories` table
- `wishListId` references `WishLists` table

## Favorites
| Column Name | Datatype | Constraints  |
|-------------|----------|--------------|
| id          | INTEGER  | PK, NOT NULL |
| itemId      | INTEGER  | NOT NULL, FK |
| userId      | INTEGER  | NOT NULL, FK |

- `itemId` references `Items` table
- `userId` references `Users` table