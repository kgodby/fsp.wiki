## Evernote Clone Schema



#### Note:

name | type | details
--- | --- | ---
`id` |  *integer* | null false, primary_key
`notebook_id` | *integer* | null false, foreign_key
`title`| *string* | null false
`body`| *text* | null true
`tag_ids` | *integer* | null true
`trash`| *boolean*| null false

* index on `notebook_id`, unique true
* index on  `title`, unique true


#### Notebook:

name | type | details
--- | --- | ---
`id` |  *integer* | null false, primary key
`note_id` | *integer* | null false, foreign_key
`title`| *string* | null false 
`user_id`| *integer* | null false
* index on `note_id`, unique true
* index on `title`, unique true


#### Tag:

name | type  | details
--- | --- | --
`id` |  *integer* | null false, primary key
`note_ids`| *integer* | null false, unique: false, foreign_key
`title`| *string* | null false

* index on  `note_id`
* index on `title`

#### User:

name | type  | details
--- | --- | --
`id` |  *integer* | null false, primary key
`username`| *string* | null false, unique true
`email` | *string* | null false, unique true
`password_digest`| *string* | null false
`session_token`| *string* | null false

* index on `username`, unique true
* index on `session_token`, unique true

