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
|updated_at|datetime|not null


**user_nickname_link**

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|nickname|string|not null|
|user_id|integer|not null, indexed, foreign key|
|server_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null


**messages**

|column name|data type|details|
|------|---|---|
|id|integer|not null, primary key|
|discord_username|string|not null, indexed, unique|
|content|string|not null|
|user_id|integer|not null, indexed, foreign key|
|channel_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null


**server**

|column name|data type|details|
|------|---|---|
|id|integer|not null, primary key|
|server_name|string|not null, indexed|
|server_admin_id|integer|not null, indexed, foreign key|
|public|boolean|not null, default: true|
|channel_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null


**channel**

|column name|data type|details|
|------|---|---|
|id|integer|not null, primary key|
|channel_name|string|not null, indexed|
|server_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null

**role**

|column name|data type| details|
|--|--|--|
|id|integer|not null, primary key|
|role_name|string|not null, indexed|
|role_permissions|array| |
|server_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

**user_role_link**
|column name|data type| details|
|--|--|--|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|role_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

**user_server_link**

|column name|data type|details|
|------|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|server_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null


**friends_link**

|column name|data type|details|
|------|---|---|
|id|integer|not null, primary key|
|user1_id|integer|not null, indexed, foreign key|
|user2_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null
