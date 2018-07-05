   ## users
|column name|data type|   details    | 
|  :-------:  |    :---:|    :----:     |
|id         |  integer  |not null |
|username   |  string  |not null, unique |
|first name   |  string  |not null |
|last name   |  string  |not null|
|email   |  string  |not null, unique |
|zip code   |  integer  | |
|birthday   |  date  | |
|password digest |  string  |not null|
|session token |  string  |not null, unique|
|profile picture url   |  string  |  |
|created at |  datetime  |not null|
|updated at |  datetime  |not null|
### associations
* has many authored reviews
 ## business type
|column name|data type|   details    | 
|  :-------:  |    :---:|    :----:     |
|id         |  integer  |not null |
|name         |  string  |not null, unique |
|created at |  datetime  |not null|
|updated at |  datetime  |not null|
### associations
* has many businesses
## business
|column name|data type|   details    | 
|  :-------:  |    :---:|    :----:     |
|id         |  integer  |not null |
|name         |  string  |not null, unique |
|address |  string  |not null|
|hours |  string  |not null|
|phone   |  string  |  not null|
|website   |  string  |not null|
|images   |  string  | |
|latitude   |  float  | |
|longitude   |  float  | |
|business type id |  integer  |not null, indexed|
|created at |  datetime  |not null|
|updated at |  datetime  |not null|
### associations
* has many reviews
* belongs to business type
## review
|column name|data type|   details    | 
|  :-------:  |    :---:|    :----:     |
|id         |  integer  |not null |
|title         |  string  |not null|
|body |  text  |not null|
|rating |  integer  |not null, (1..5)|
|user id |  integer  |not null, indexed|
|business id |  integer  |not null, indexed|
|image   |  string  | |
|created at |  datetime  |not null|
|updated at |  datetime  |not null|
### associations
* belongs to author
* belongs to business


