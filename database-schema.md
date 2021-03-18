## Users

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| firstName | string | not null |
| lastName | string | not null |
| username | string | not null |
| email | string | not null, indexed, unique |
| hashedPassword | string | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* User can have many songs
* User can have many likes
* User can have leave many comments

## Songs
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | string | not null |
| releaseDate | date | not null |
| songPath | string | not null |
| userId | integer | not null, foreign key (users.id) |
| genreId | integer | not null, foriegn key (genres.id) |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Songs belongs to one User
* 

## Likes
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| userId | integer | not null, foreign key (users.id) |
| songId | integer | not null, foreign key (songs.id) |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |

## Genres 
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| name | string | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |

## Comments
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| content | text | not null |
| userId | integer | not null, foreign key (users.id) |
| songId | integer | not null, foreign key (songs.id) |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |





