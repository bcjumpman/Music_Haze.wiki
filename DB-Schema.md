

## Users
* `id`: Integer, primary key
* `email`: String, not null, unique
* `username`: String, not null, unique
* `password`: String, not null
* `first_name`: String, not null
* `last_name`: String, not null
* `is_artist`: Boolean, not null
* `artist_name`: String, unique
* `artist_country`: String
* `artist_bio`: Text
* `created_at`: Datetime
* `updated_at`: Datetime

***

## Songs
* `id`: Integer, primary key
* `user_id`: Integer, foreign key
* `song_url`: String
* `name`: String, not null
* `duration`: Integer, not null
* `cover_art`: String, not null
* `plays`: Integer
* `genres`: String, not null
* `is_private`: Boolean, not null
* `created_at`: Datetime
* `updated_at`: Datetime

_`user_id` references `users` table_


***

## Comments
* `id`: Integer, primary key
* `user_id`: Integer, foreign key
* `song_id`: Integer, foreign key
* `body`: Text, not null
* `created_at`: Datetime
* `updated_at`: Datetime

_`user_id` references `users` table_ <br>
_`song_id` references `songs` table_

***

## Likes
* `id`: Integer, primary key
* `user_id`: Integer, foreign key
* `song_id`: Integer, foreign key
* `created_at`: Datetime

_`user_id` references `users` table_ <br>
_`song_id` references `songs` table_


## Database Schema Diagram   

![image](https://github.com/bcjumpman/Music_Haze/assets/29231908/77994730-813b-41bd-b0e5-793def1f2336)
