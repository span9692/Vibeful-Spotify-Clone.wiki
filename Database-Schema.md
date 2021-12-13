<p>
  <a href="https://dbdiagram.io/d/61aab17c8c901501c0e00233">Database Schema</a>
</p>

 ![Database schema](https://cdn.discordapp.com/attachments/917541871457275925/919842362950316042/unknown.png)
  <br>


# `Users`
| column name      | data type     | details               |
|----------------  |---------------|-----------------------|
| id               | integer       | not null, primary key |
| first_name       | varchar(40)   | not null              |
| last_name        | varchar(40)   | not null              |
| profile_picture  | varchar(255)       | not null              |
| email            | varchar(255)   | not null, unique      |
| hashedPassword   | varchar(255) | not null              |


# `Follow_list`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| follower_id | integer   | not null, foreign key, primary key |
| followee_id | integer   | not null, foreign key, primary key |
* `follower_id` references `Users(id)` table
* `followee_id` references `Users(id)` table


# `Playlists`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| playlist_name | var(50)   | not null              |
| owner_id      | integer   | not null, foreign key |
| playlist_pic  | varchar(255)   | not null |
* `owner_id` references `Users(id)` table


# `Songs`
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | integer       | not null, primary key |
| title          | varchar(50)   | not null              |
| artist         | varchar(50)   | not null              |
| album          | varchar(50)   | not null              |
| genre          | varchar(50)   | not null              |
| url            | varchar(255)  | not null              |
| cover          | varchar(255)  | not null              |

# `Playlist_songs`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| playlist_id   | integer   | not null, foreign key, primary_key |
| songs_id      | integer   | not null, foreign key, primary_key |
* `playlist_id` references `Playlist(id)` table
* `songs_id` references `Songs(id)` table








