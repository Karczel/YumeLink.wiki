# UML class Relationships to Relation tables explanation
## 1. User posts content

![Screenshot 2024-11-13 160018](https://github.com/user-attachments/assets/60d7e537-d6be-40dd-af27-de58953e1096)

This relation represents posts made by users in the system. Each user can create multiple posts, allowing for a one-to-many relationship between the User table and the Post table

## 2. Chatroom
![Chatroom 2024-11-13 160124](https://github.com/user-attachments/assets/73f8628d-1bca-45f7-92b5-307bf1307e8a)

This relation represents chat rooms that users can join. Each chat room is identified by a unique chat_id and has a chat_name for easy identification. Users can participate in multiple chat rooms, enabling group conversations or topic-specific discussions within the application.

## 3. User Block
![User Block 2024-11-13 160153](https://github.com/user-attachments/assets/6eec88fa-77dc-4bf0-a419-b211ccf87ad5)

This relation represents the blocking relationships between users, allowing for a many-to-many association where one user can block multiple users

## 4. User Follow
![Userfollow 2024-11-13 160307](https://github.com/user-attachments/assets/b93a2b70-db5a-429d-a634-20346a38c05c)

This relation represents the following relationships between users, allowing for a many-to-many association where one user can follow each other.

## 5. Message
![Message 2024-11-13 160352](https://github.com/user-attachments/assets/dd20fa33-fd2f-4ea8-a476-9f2e3599cebc)

## 6.
## 7.
## 8.
## 9.

# Translated Relations Result
| Relation    | Attribute                     | Foreign keys                                     |
|-------------|-------------------------------|--------------------------------------------------|
| Post        | post_id<br>user_id<br>p_content<br>timestamp | user_id: User(user_id)                          |
| Follower    | user_id<br>follower_id           | user_id: User(user_id)<br>follower_id: User(user_id) |
| Blocker     | blocker_id<br>blocked_id         | blocker_id: User(user_id)<br>blocked_id: User(user_id) |
| User        | user_id<br>username<br>email<br>password<br>name<br>bio |                                                 |
| UserChat    | user_id<br>chat_id               | user_id: User(user_id)<br>chat_id: ChatRoom(chat_id) |
| ChatRoom    | chat_id<br>chat_name             |                                                 |
| Message     | message_id<br>user_id<br>chat_id<br>ms_content<br>timestamp | user_id: User(user_id)<br>chat_id: ChatRoom(chat_id) |
| Comment     | comment_id<br>user_id<br>post_id<br>c_content<br>timestamp | user_id: User(user_id)<br>post_id: Post(post_id) |
| Tag         | tag_id<br>tag_content            |                                                 |
| PostTag     | tag_id<br>post_id                | tag_id: Tag(tag_id)<br>post_id: Post(post_id)      |
| Likes       | like_id<br>user_id<br>post_id      | user_id: User(user_id)<br>post_id: Post(post_id)   |
| Shares      | share_id<br>user_id<br>post_id<br>share_type | post_id: Post(post_id)<br>user_id: User(user_id)   |
