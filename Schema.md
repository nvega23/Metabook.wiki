## `Users`

| Column name       | date type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null, indexed, unique |
| `session_token`   | string    | not null, indexed, unique |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

+ index on email, unique: true
+ index on session_token, unique: true
+ has_many friends
+ has_many posts
+ has_many likes

## `Posts`

| Column name       | date type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null, indexed, unique |
| `session_token`   | string    | not null, indexed, unique |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

+ user_id is a foreign key
+ indexed at user_id
+ belongs_to user
+ has_many likes

## `Friends`

| Column name       | date type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null, indexed, unique |
| `session_token`   | string    | not null, indexed, unique |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

+ user_id is a foreign key
+ friend_id is a foreign key
+ indexed at user_id
+ indexed at friend_id
+ indexed on [user_id, friend_id], unique: true
+ belongs_to user

## `Likes`

| Column name       | date type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null, indexed, unique |
| `session_token`   | string    | not null, indexed, unique |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

+ user_id is a foreign key
+ post_id is a foreign key
+ indexed at user_id
+ indexed at post_id
+ belongs_to user
+ belongs_to post

## `Comments`

| Column name       | date type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null, indexed, unique |
| `session_token`   | string    | not null, indexed, unique |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

+ user_id is a foreign key
+ post_id is a foreign key
+ indexed at user_id
+ indexed at post_id
+ belongs_to user
+ belongs_to post
+ Footer



