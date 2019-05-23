**users**

|column name|data type|details|
|------|---|---|
|id|integer|not null, primary key|
|discord_username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|profile_icon_url|string| |
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

**user_nickname_link**

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|nickname|string|not null|
|user_id|integer|not null, indexed, foreign key|
|server_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null

* `user_id` references `users`
* index on `user_id`
* `server_id` references `servers`
* index on `server_id`

**servers**

|column name|data type|details|
|------|---|---|
|id|integer|not null, primary key|
|server_name|string|not null, indexed|
|server_admin_id|integer|not null, indexed, foreign key|
|public|boolean|not null, default: true|
|created_at|datetime|not null|
|updated_at|datetime|not null

* `server_admin_id` references `users`
* index on `server_admin_id`

**channels**

|column name|data type|details|
|------|---|---|
|id|integer|not null, primary key|
|channel_name|string|not null, indexed|
|server_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null

* index on `channel_name`
* `server_id` references `servers`
* index on `server_id`

**messages**

|column name|data type|details|
|------|---|---|
|id|integer|not null, primary key|
|content|string|not null|
|user_id|integer|not null, indexed, foreign key|
|channel_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null

* `user_id` references `users`
* index on `user_id`
* `channel_id` references `channels`
* index on `channel_id`


**roles**

|column name|data type| details|
|--|--|--|
|id|integer|not null, primary key|
|role_name|string|not null, indexed|
|role_permissions|array| |
|server_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on `role_name`
* `server_id` references `servers`
* index on `server_id`

**user_role_links**

|column name|data type| details|
|--|--|--|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|role_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* `user_id` references `users`
* index on `user_id`
* `role_id` references `roles`
* index on `role_id`

**user_server_links**

|column name|data type|details|
|------|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|server_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null

* `user_id` references `users`
* index on `user_id`
* `server_id` references `servers`
* index on `server_id`


**friends_links**

|column name|data type|details|
|------|---|---|
|id|integer|not null, primary key|
|user1_id|integer|not null, indexed, foreign key|
|user2_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null

* `user1_id` references `users`
* index on `user1_id`
* `user2_id` references `users`
* index on `user2_id`
