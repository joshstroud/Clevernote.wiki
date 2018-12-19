## `Users`

| Column Name       | Data Type | Details                   |
| ----------------- | --------- | ------------------------- |
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

• A user has notes, notebooks, taggings, and tags

## `Notes`

| Column Name   | Data Type | Details                        |
| ------------- | --------- | ------------------------------ |
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `body`        | text      |                                |
| `author_id`   | integer   | not null, indexed, foreign key |
| `notebook_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

• A note belongs to a user and a notebook.

• A note has taggings and tags.

## `Notebooks`

| Column Name  | Data Type | Details                        |
| ------------ | --------- | ------------------------------ |
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null                       |
| `owner_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

• A notebook belongs to a user.

• A notebook has notes.

## `Tags`

| Column Name  | Data Type | Details               |
| ------------ | --------- | --------------------- |
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null              |
| `owner_id`   | integer    | not null, integer, foreign_ke y|
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

• A tag has a tagging, and belongs to a user. Through tagging, a tag belongs to a note.

## `Taggings`

Joins table between tags and notes

| Column Name  | Data Type | Details                        |
| ------------ | --------- | ------------------------------ |
| `id`         | integer   | not null, primary key          |
| `tag_id  `   | integer   | not null, indexed, foreign key |
| `note_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

• A tagging belongs to a tag, and a note.
