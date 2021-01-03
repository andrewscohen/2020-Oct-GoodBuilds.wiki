![copy_of_goodbuilds_new](https://user-images.githubusercontent.com/66930118/103468042-43b40f00-4d23-11eb-99a6-244f10a8fa46.png)

Will put a picture of our database schema here

Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, unique          |
| `email`           | string    | not null,  unique         |
| `firstName`       | string    | not null                  |
| `lastName`        | string    | not null                  |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- Sequelize `hasOne` `work_shops` association
- Sequelize `hasMany` `reviews` association


  
## `work_shops`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `buildStatus`        | string    | not null                       |
| `projectDeadline`    | integer   | not null,  foreign key |
| `user_id`            | integer   | not null,  foreign key |
| `project_id     `    | integer   | not null,  foreign key |
| `review_id`          | integer   | not null,  foreign key         |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- `user_id` references `Users` table
- `project_id` references `Projects` table
- `review_id` references `Reviews` table
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Projects` association
  
## `reviews`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `difficultyLevel` | integer   | not null,  foreign key         |
| `content`         | string    | not null                       |
| `rating`          | integer   | not null                       |
| `completionTime`  | datetime  | not null                       |
| `user_id`         | integer   | not null,  foreign key         |
| `project_id`      | integer   | not null,  foreign key         |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `user_id` references `Users` table
- `project_id` references `Projects` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Work_shops` association
- Sequelize `hasOne` `Projects` association

## `projects`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `brand`           | string    | not null                       |
| `furniture_type`  | string    | not null                       |
| `serialNumber`    | integer   | not null                       |
| `description`     | text      | not null                       |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |


- Sequelize `belongsTo` `work_shops` association
- Sequelize `belongsTo` `reviews` association

//Possible addition?
- table for furniture types in use of (dropdowns)