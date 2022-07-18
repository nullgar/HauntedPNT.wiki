
![HauntedPNT](https://user-images.githubusercontent.com/61948122/179573879-3467e1d9-a880-4bc8-93e3-003a1e7282c6.png)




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

## Users Relationships 
* A User has many Locations
* A User has many Reviews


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

## Reviews Relationships 
* A Review belongs to one User
* A review belongs to one Location



## Images 
column name | data type | details
-- | -- | --
id |int | not null, primary key
locationId | int | not null
url | varchar | not null
createdAt | timestamp | not null
updatedAt | timestamp | not null

* locationId references location.id

## Images Relationships 
* Images belong to one Location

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

## Location Relationships 
* A Location belongs to one User
* A location has many Images
* A Location has many reviews
