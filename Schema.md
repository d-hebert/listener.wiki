## users
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null              |
| email           | string    | not null              |
| password_digest | string    | not null              |
| session_token   | string    | not null              |
| artist          | boolean   | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* index on ```username, unique: true```
* index on ```email, unique: true```
* index on ```session_token, unique: true```

## artists
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| artist_name | string    | not null              |

* index on ```artist_name, unique: true```

## songs
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| song_name   | string    | not null              |
| album_id    | integer   | not null              |
| artist_id   | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on ```song_name```
* index on ```artist_id```
* index on ```album_id```

## albums
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| album_title | string    | not null              |
| artist_id   | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on ```album_title```
* index on ```artist_id```

## playlists
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| playlist_title | string    | not null              |
| user_id        | integer   | not null              |
| song_ids       | integer   | array: true, not null |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

* index on ```playlist_title```
* index on ```user_id```

## follows
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| artist_id   | integer   |                       |
| playlist_id | integer   |                       |
| artist_id   | integer   |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


* index on ```user_id```
* index on ```artist_id```
* index on ```playlist_id```

## friends
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| friend_id   | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on ```user_id```
* index on ```friend_id```