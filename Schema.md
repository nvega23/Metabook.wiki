## `Users`

| column name  | date type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `project_id` | integer   | not null, indexed, foreign key |
| `user_id     | integer   | not null, indexed, foreign key |

+ `project_id` references `projects`
+ `belongs_to project`