# `Users`
## **column name** | **data type** | **details**    

***

* id          |         integer    |     primary key, not null
* username     |        string      |    unique, not null
* session_token  |      string       |   unique, not null
* password_digest |     string       |   not null
* review_count     |    integer       |  not null
* created_at        |   datetime       | not null
* updated_at         |  datetime       | not null


***


# `Business`
## **column name** | **data type** | **details**    

***

* id             |      integer      |   primary key, not null
* name        |     string        |  unique, not null
* address    |    string        |  unique, not null
* phone_number | integer | unique, not null
* city   |   string        |  not null
* state         integer         not null
* zip_code | integer | not null
* stars    |      integer |        not null
* review_count | integer | not null
* created_at        |   datetime       | not null
* updated_at     |      datetime   |     not null



***
# `Review`
## **column name** | **data type** | **details**    

***

* id             |      integer      |   primary key, not null
* user_id        |     integer        |  foreign_key, not null
* business_id    |    integer        |  foreign_key, not null
* body | text | not null
* date   |   integer        |  not null
* created_at        |   datetime       | not null
* updated_at     |      datetime   |     not null

***
# `Photos`
## **column name** | **data type** | **details**    

***

* id             |      integer      |   primary key, not null
* business_id        |     integer        |  foreign_key, not null
* user_id    |    integer        |  foreign_key
* created_at        |   datetime       | not null
* updated_at     |      datetime   |     not null


***
# `Hours`
## **column name** | **data type** | **details**    

***

* id             |      integer      |   primary key, not null
* business_id        |     integer        |  foreign_key, not null
* created_at        |   datetime       | not null
* updated_at     |      datetime   |     not null



