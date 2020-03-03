## User

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| email             | string    | not null, indexed, unique |
| first_name        | string    | not null, indexed, unique |
| last_name         | string    | not null, indexed, unique |
| favorite_movie    | string    |                           |
| favorite_actor    | string    |                           |
| favorite_director | string    |                           |
| celebrity_crush   | string    |                           |
| password_digest   | string    | not null                  |
| session_token     | string    | not null, indexed, unique |
| created_at        | date time | not null                  |
| updated_at        | date time | not null                  |

* index on ```username, unique: true``` 
* index on ```session_token, unique: true```


## Actors
| column name | data type | details              |
|-------------|-----------|----------------------|
| id          | integer   | not null primary key |
| first_name  | string    | not null             |
| last_name   | string    | not null             |


## User Reviews

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| movie_id    | integer   | not null, indexed, foreign key |
| body        | text      | not null                       |
| rating      | float     | not null                       |
| created_at  | date time | not null                       |
| updated_at  | date time | not null                       |


* ```author_id``` references the ```user```
* ```movie_id``` references a ```movie```


## Castings

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| actor_id    | integer   | not null, indexed, foreign key |
| movie_id    | integer   | not null, indexed, foreign key |
| ord         | integer   | not null                       |


* ```actor_id``` references the ```actor```
* ```movie_id``` references a ```movie```

 

## Movies

| column name  | data type   | details               |
|--------------|-------------|-----------------------|
| id           | integer     | not null, primary key |
| title        | string      | not null              |
| synopsis     | text        | not null              |   
| director     | string      | not null              |
| rating       | integer     | not null              |
| runtime      | string      | not null              |
| genre        | string      | not null              |
| release_date | string      | not null              |
| budget       | float       | not null              |
| box_office   | float       |                       |

