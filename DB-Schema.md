## Users
* `id`: Integer, primary key
* `email`: String, not null, unique
* `username`: String, not null, unique
* `password`: String, not null
* `first_name`: String, not null
* `last_name`: String, not null
* `is_artist`: Boolean, not null
* `artist_name`: String, not null
* `artist_country`: String, not null
* `artist_bio`: Text, not null
* `created_at`: Datetime, not null
* `updated_at`: Datetime, not null

***

## Songs
* `id`: Integer, primary key
* `user_id`: Integer, foreign key
* `song_url`: String
* `name`: String, not null
* `duration`: Integer, not null
* `cover_art`: String, not null
* `plays`: Integer
* `created_at`: Datetime, not null
* `updated_at`: Datetime, not null

_`user_id` references `users` table_


***

## Comments
* `id`: Integer, primary key
* `user_id`: Integer, foreign key
* `song_id`: Integer, foreign key
* `body`: Text, not null
* `created_at`: Datetime, not null
* `updated_at`: Datetime, not null

_`user_id` references `users` table_ <br>
_`song_id` references `songs` table_

***

## Likes
* `id`: Integer, primary key
* `user_id`: Integer, foreign key
* `song_id`: Integer, foreign key
* `created_at`: Datetime, not null

_`user_id` references `users` table_ <br>
_`song_id` references `songs` table_

***

## Playlists
* `id`: Integer, primary key
* `user_id`: Integer, foreign key
* `name`: String, not null, unique
* `created_at`: Datetime, not null
* `updated_at`: Datetime, not null

_`user_id` references `users` table_

***

## Playlist_songs
* `id`: Integer, primary key
* `playlist_id`: Integer, foreign key
* `song_id`: Integer, foreign key
* `order`: Integer
* `created_at`: Datetime, not null
* `updated_at`: Datetime, not null

_`playlist_id` references `playlists` table_ <br>
_`song_id` references `songs` table_

***


## Database Schema Diagram   

![image](https://github.com/bcjumpman/Group_Python_Project/assets/29231908/07bff9cc-98b1-465a-939b-2f658b14b0ac)