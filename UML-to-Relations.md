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

This relation represents messages sent by users in chat rooms. Each message is associated with one user (sender_id) and one chat room (chat_id). However, each chat room can contain multiple messages, reflecting the many-to-one relationship between Message and ChatRoom

## 6. Comment
![Comment 2024-11-13 160715](https://github.com/user-attachments/assets/577f525b-1a29-4d06-973a-47f7aab03ca3)


This table represents comments made by users on posts. Each comment is linked to a specific user (sender_id) and a specific post (post_id). This setup allows each post to have multiple comments from different users, reflecting the one-to-many relationship between Post and Comment.

## 7. Tag
![Tag 2024-11-13 160756](https://github.com/user-attachments/assets/679afe8d-b1cf-40c3-b1b0-48d1bf174ca1)


The table serves to organize and categorize posts within the application, allowing users to easily find and filter posts based on relevant keywords. Each tag can be associated with one or more posts, and each post can have multiple tags, facilitating a many-to-many relationship between posts and tags.

## 8. Likes
![Likes 2024-11-13 160901](https://github.com/user-attachments/assets/275726c5-d3c9-4965-acff-ad9ffcf45dfa)


Each record represents a like given by a specific user (liker_id) on a specific post (post_id). This setup enables a many-to-many relationship between User and Post, as each user can like multiple posts, and each post can receive multiple likes.

## 9. Shares
![Shares 2024-11-13 160930](https://github.com/user-attachments/assets/2d7b2186-33da-4149-854b-f7261c833c8c)


Each user can share multiple posts, and each post can be shared by multiple users, creating a many-to-many relationship between User and Post through the Shares table.

# Translated Relations Result
| Relation    | Attribute                     | Foreign keys                                     |
|-------------|-------------------------------|--------------------------------------------------|
| Post        | post_id<br>user_id<br>p_content<br>timestamp<br>filter_content | user_id: User(user_id)                          |
| Follower    | user_id<br>follower_id<br>notify           | user_id: User(user_id)<br>follower_id: User(user_id) |
| Blocker     | blocker_id<br>blocked_id         | blocker_id: User(user_id)<br>blocked_id: User(user_id) |
| User        | user_id<br>username<br>email<br>password<br>name<br>bio<br>profile<br>header<br>color<br>language<br>filter_content |                                                 |
| UserChat    | user_id<br>chat_id               | user_id: User(user_id)<br>chat_id: ChatRoom(chat_id) |
| ChatRoom    | chat_id<br>chat_name<br>chat_owner<br>profile             |                                                 |
| Message     | message_id<br>user_id<br>chat_id<br>ms_content<br>timestamp | user_id: User(user_id)<br>chat_id: ChatRoom(chat_id) |
| Comment     | comment_id<br>user_id<br>post_id<br>c_content<br>timestamp | user_id: User(user_id)<br>post_id: Post(post_id) |
| Tag         | tag_id<br>tag_content            |                                                 |
| PostTag     | tag_id<br>post_id                | tag_id: Tag(tag_id)<br>post_id: Post(post_id)      |
| Like       | like_id<br>user_id<br>post_id<br>like_type      | user_id: User(user_id)<br>post_id: Post(post_id)   |
| Share      | share_id<br>user_id<br>post_id<br>share_type | post_id: Post(post_id)<br>user_id: User(user_id)   |
|Report|report_id<br>report_of<br>reporter_id<br>report_type<br>content|report_of : Class object User, Post, Comment, Chatroom, Message<br>reporter_id : User(user_id)|
|PostImage|postimage_id<br>post_id<br>image|post_id : Post(post_id)|
|Notification|notification_id<br>notification_of<br>receiver_id<br>is_read<br>timestamp|notification_of : Class object Follow, Like, Share, Post, Comment, Message<br>receiver_id : User(user_id)|
|Interest|interest_id<br>user_id<br>tag_id| user_id:User(user_id)<br> tag_id:Tag(tag_id)|
|Disinterest|disinterest_id<br>user_id<br>tag_id| user_id:User(user_id)<br> tag_id:Tag(tag_id)|
