<p>
  <a href="https://dbdiagram.io/d/61aab17c8c901501c0e00233">Database Schema</a>
</p>

 ![Database schema](https://cdn.discordapp.com/attachments/917541871457275925/919842362950316042/unknown.png)
  <br>


# `Users`
| column name      | data type     | details               |
|----------------  |---------------|-----------------------|
| id               | integer       | not null, primary key |
| first_name       | varchar(50)   | not null              |
| last_name        | varchar(50)   | not null              |
| profile_picture  | varchar       | not null              |
| email            | varchar(50)   | not null, unique      |
| hashedPassword   | string.binary | not null              |
| createdAt        | datetime      | not null              |
| updatedAt        | datetime      | not null              |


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








