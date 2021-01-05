![GoodBuildsRevisionJan4](https://user-images.githubusercontent.com/66930118/103569478-58181900-4e95-11eb-9adb-eb0c245db447.png)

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

- Sequelize `hasOne` `UserProjects` association
- Sequelize `hasMany` `Reviews` association


  
## `UserProjects`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `buildStatus`        | string    | not null                       |
| `projectDeadline`    | integer   | not null,  foreign key |
| `user_id`            | integer   | not null,  foreign key |
| `project_id     `    | integer   | not null,  foreign key |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- `user_id` references `Users` table
- `project_id` references `Projects` table
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Projects` association
  
## `Reviews`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `difficultyLevel` | integer   | not null,  foreign key         |
| `content`         | string    | not null                       |
| `rating`          | integer   | not null                       |
| `completionTime`  | string    | not null                       |
| `user_id`         | integer   | not null,  foreign key         |
| `project_id`      | integer   | not null,  foreign key         |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `user_id` references `Users` table
- `project_id` references `Projects` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `UserProjects` association
- Sequelize `hasOne` `Projects` association

## `Projects`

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


- Sequelize `belongsTo` `UserProjects` association
- Sequelize `belongsTo` `Reviews` association

//Possible addition?
- table for furniture types in use of (dropdowns)