## Users

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| firstName | string | not null |
| lastName | string | not null |
| username | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* User can have many Songs
* User can have many Likes
* User can have leave many Comments

## Songs
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | string | not null |
| releaseDate | date | not null |
| songPath | string | not null |
| imagePath | string | nullable, default |
| userId | integer | not null, foreign key (users.id) |
| genreId | integer | not null, foriegn key (genres.id) |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Songs belongs to one User
* Songs has many Likes
* Songs has many Comments
* Songs has one Genre

## Likes
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| userId | integer | not null, foreign key (users.id) |
| songId | integer | not null, foreign key (songs.id) |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Likes belongs to a User
* Likes belongs to a Song

## Genres 
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| name | string | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Genre can have many songs

## Comments
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| content | text | not null |
| userId | integer | not null, foreign key (users.id) |
| songId | integer | not null, foreign key (songs.id) |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Comments belongs to a User
* Comments belongs to a Song





