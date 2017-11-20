# Database Schema

## `users`
|column name      |data type     |details                   |
| --------------- | ------------ | ------------------------ |
|`id`             |integer       |not null, primary key     |
|`username`       |string        |not null, indexed, unique |
|`password_digest`|string        |not null                  |
|`session_token`  |string        |not null, indexed, unique |
|`email`          |string        |not null, unique          |
|`first_name`     |string        |not null                  |
|`last_name`      |string        |not null                  |
|`profile_img_url`|string        |                          |
|`created at`     |datetime      |not null                  |
|`updated at`     |datetime      |not null                  |

## `events`
|column name             |data type     |details                       |
| ---------------------- | ------------ | ---------------------------- |
|`id`                    |integer       |not null                      |
|`organizer_id`          |integer       |not null, indexed, foreign key|
|`title`                 |string        |not null                      |
|`location`              |string        |not null                      |
|`start_date_time`       |datetime      |not null                      |
|`end_date_time`         |datetime      |not null                      |
|`img_url`               |string        |not null                      |
|`description`           |string        |not null                      |
|`category`              |string        |not null                      |
|`event_type`            |string        |not null                      |
|`privacy`               |string        |not null                      |
|`event_topic`           |string        |not null                      |
|`created_at`            |datetime      |not null                      |
|`updated_at`            |datetime      |not null                      |
* `organizer_id` references `user`

## `tickets`
|column name             |data type     |details                       |
| ---------------------- | ------------ | ---------------------------- |
|`id`                    |integer       |not null                      |
|`event_id`              |integer       |not null, indexed, foreign key|
|`name`                  |string        |not null                      |
|`quantity`              |integer       |not null                      |
|`price`                 |integer       |not null                      |
|`created_at`            |datetime      |not null                      |
|`updated_at`            |datetime      |not null                      |
* `event_id` references events

## `bookmarks`
|column name             |data type     |details                       |
| ---------------------- | ------------ | ---------------------------- |
|`id`                    |integer       |not null                      |
|`user_id`               |integer       |not null, indexed, foreign key|
|`event_id`              |integer       |not null, indexed, foreign key|
|`created_at`            |datetime      |not null                      |
|`updated_at`            |datetime      |not null                      |
* `user_id` references users
* `event_id` references events
* joins table for users and events

## `registrations`
|column name             |data type     |details                       |
| ---------------------- | ------------ | ---------------------------- |
|`id`                    |integer       |not null                      |
|`user_id`               |integer       |not null, indexed, foreign key|
|`ticket_id`             |integer       |not null, indexed, foreign key|
|`num_tickets`           |integer       |not null                      |
|`created_at`            |datetime      |not null                      |
|`updated_at`            |datetime      |not null                      |
* `user_id` references users
* `ticket_id` references tickets