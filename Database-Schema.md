# Database Schema

## `Users`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| username  | string(30) | not null, unique |
| email  | string(256)  | not null, unique |
| imageUrl  | string  | |
| hashedPassword  | string | not null |
| created_at  | datetime | not null |
| updated_at  | datetime | not null |

## `Images`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| title  | string(30) | not null |
| description  | string(300)  | |
| imageUrl  | string | not null |
| albumId  | integer | foreign key |
| userId  | integer | foreign key, not null |
| created_at  | datetime | not null |
| updated_at  | datetime | not null |
* `albumId` references `Albums` table
* `userId` references `Users` table

## `Albums`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| title  | string(30) | not null |
|description  | string(300)  | |
| userId  | integer | foreign key, not null |
| created_at  | datetime | not null |
| updated_at  | datetime | not null |
* `userId` references `Users` table

## `ImageFavorites`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| comment  | string(300) | not null |
| imageId  | integer | foreign key |
| userId  | integer | foreign key, not null |
| created_at  | datetime | not null |
| updated_at  | datetime | not null |
* `imageId` references `Images` table
* `userId` references `Users` table