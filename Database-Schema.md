Link https://dbdiagram.io/d/61a9744a8c901501c0de5b64

![Spotify Clone - Database schema](https://github.com/span9692/Spotify-Python-Project/blob/66a479025fa695aea0448e10f5e27e037c043261/spotify-clone.png)

<p align="center">
  <a href="https://https://dbdiagram.io/d/61a9744a8c901501c0de5b64
  " target="_blank"><img src="https://github.com/span9692/Spotify-Python-Project/blob/66a479025fa695aea0448e10f5e27e037c043261/spotify-clone.png"
  alt="Database Schema"/></a>
  <br>
  <em>(Click on image for link to dbdiagram.io) </em>
</p>

# `Users`
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | integer       | not null, primary key |
| first_name     | varchar(50)   | not null              |
| last_name      | varchar(50)   | not null              |
| email          | varchar(50)   | not null, unique      |
| hashedPassword | string.binary | not null              |
| createdAt      | datetime      | not null              |
| updatedAt      | datetime      | not null              |


# `Follows`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| follower_id | integer   | not null, foreign key |
| followee_id | integer   | not null, foreign key |
| createdAt   | timestamp | not null              |
| updatedAt   | timeStamp | not null              |
* `follower_id` references `Users` table
* `followee_id` references `Users` table


# `Playlists`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| playlist_name | integer   | not null              |
| owner_id      | integer   | not null, foreign key |
| createdAt     | timestamp | not null              |
| updatedAt     | timeStamp | not null              |
* `owner_id` references `Users` table


# `Songs`
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | integer       | not null, primary key |
| title          | varchar(50)   | not null              |
| artist         | varchar(50)   | not null              |
| album          | varchar(50)   | not null              |
| genre          | varchar(50)   | not null              |
| createdAt      | datetime      | not null              |
| updatedAt      | datetime      | not null              |


# `Playlist_songs`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| playlist_id   | integer   | not null, foreign key |
| songs_id      | integer   | not null, foreign key |
| createdAt     | timestamp | not null              |
| updatedAt     | timeStamp | not null              |
* `playlist_id` references `Playlist` table
* `songs_id` references `Songs` table








