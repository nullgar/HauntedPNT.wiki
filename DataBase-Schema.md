
![HauntedPNT](https://user-images.githubusercontent.com/61948122/179121233-3b2bac41-a1dd-424b-8595-bac163868829.png)


[DB Schema ](https://dbdiagram.io/d/62b4e30f69be0b672c2fe423)

## Users
column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string(100) | not null, unique
email | email | not null, unique
hashedPassword | string.binary | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* username and email must have unique values


## Reviews
column name | data type | details
-- | -- | --
id | int | not null, primary key
userId | int | not null
locationId | int | not null
review | varchar | not null
rating | int | not null
createdAt | timestamp | not null
updatedAt | timestamp | not null


* userId references users.id
* locationId references location.id

## Images 
column name | data type | details
-- | -- | --
id |int | not null, primary key
locationId | int | not null
url | varchar | not null
createdAt | timestamp | not null
updatedAt | timestamp | not null

* locationId references location.id

# Location 
column name | data type | details
-- | -- | --
id | int | not null, primary key
userId |int| not null
address |varchar| not null
city |varchar| not null
state |varchar| not null
country |varchar| not null
name |varchar| not null
legend |varchar| not null
createdAt | timestamp | not null
updatedAt | timestamp | not null
* userId references users.id
