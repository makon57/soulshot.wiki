# Users
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| username | string(50) | not null, unique |
| email | string(255) | not null, unique |
| hashedPassword |  string(255)  | not null |
| createdAt |  date  | not null |
| updatedAt |  date  | not null |

* hasMany Comments
* hasMany Albums

# Albums
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| userId | integer | not null, FK(Users) |
| name | string(255) | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsTo Users
* hasMany Images

# Images
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | not null, unique|
| userId | integer | not null, FK(Users) |
| albumId | integer | not null, FK(Albums) |
| imageUrl | string(255) | not null |
| description | text | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsToMany Albums
* belongsTo Users
* hasMany Comments

# Comments
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| userId | integer| not null, FK(Users)|
| imageId | integer | not null, FK(Images)|
| text | text | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsTo Users
* belongsTo Images

![SoulShot Database Schema](https://i.imgur.com/GxIZI4P.png)