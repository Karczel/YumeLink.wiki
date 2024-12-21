# UML class Relationships to Relation tables explanation

**Updating**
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
