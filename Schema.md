## Schema

### Users

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| email | string | not null, unique |
| username | string | not null, unique |
| password_digest | bytea | not null |
| photo_url | string | not null |

* has_many Digimon
* has_many Media

### Digimon

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| name | string | not null |
| level | string | not null |
| previous_form | array | |
| next_form | array | |
| bio | text | not null |
| photo_url | string | not null |

* belongs_to User

### Media

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| name | string | not null |
| type | string | not null |
| bio | text | not null |
| photo_url | string | not null |

* belongs_to User