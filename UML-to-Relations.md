# UML class Relationships to Relation tables explanation
**Updating**<br>
Translating directly from UML we've got:
| Relation    | Attribute                       |
|---------------|-------------------------------|
|Post           | post_id<br>post_content<br>timestamp<br>filter_content |
|User           | user_id |
|ChatRoom       | chatroom_id |
|ChatRequest    | chat request_id<br>action<br>status |
|ChatRole       | chatrole_id |
|ChatRank       | chatrank_id<br>allowed_actions |
|Message        | message_id<br>message_content<br>timestamp |
|Comment        | comment_id<br>comment_content<br>timestamp |
|Tag            | tag_id<br>tag_content |
|Like           | like_id<br>like_type |
|Share          | share_id<br>share_type |
|Report         | report_id<br>report_content<br>is_justified |
|ReportType     | report type_id<br>reporttype_name<br>reporttype_content |
|Notification   | notification_id<br>is_read<br>timestamp |

_Image_ from UML can be merged into _PostImage_ and will be explained in the following translation

## 1. Post have likes
![image](https://github.com/user-attachments/assets/b64ab812-f65c-4096-b3a0-cb08318cdbdc)
<br>
**Explaination:** Each Post can get many to no Likes, but a Like belongs to a Post

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
|Like|...<br>post_id|post_id : Post(post_id)|

## 2. User posts content
![image](https://github.com/user-attachments/assets/00380414-409b-4f04-aa7f-eec9be3fad2d)
<br>
**Explaination:** User posts a Post, but a post can have only one User.

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
|Post|...<br>user_id|user_id  : User(user_id)|

## 3. Posts have tags
![image](https://github.com/user-attachments/assets/0edaf838-d528-4493-ae13-c6c983a4bbad)
<br>
**Explaination:** Post can have many to no Tags, while a Tag always atleast have 1 post

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
|PostTag|tag_id<br>post_id|tag_id : Tag(tag_id)<br>post_id : Post(post_id)|

## 4. Post have comments
![image](https://github.com/user-attachments/assets/71f70722-9de3-4286-b4a3-01bd7a5eb129)
<br>
**Explaination:** Post may have many to no Comments, but Comment belongs to one Post.

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
|Comment|...<br>post_id|post_id : Post(post_id)|

## 5. Post have shares
![image](https://github.com/user-attachments/assets/07a5e660-b33f-408f-9b39-63a4ebc07b2a)
<br>
**Explaination:** Post may have many to no Shares, but Share belongs to one Post.

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
|Share|...<br>post_id|post_id : Post(post_id)|

## 6. Post may or may not have many images 
![image](https://github.com/user-attachments/assets/5ea4cd61-9375-4216-8dbf-75611bb81f78)
<br>
**Explaination:** 

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 7. Post creation sends notifications to followers with notify on
![image](https://github.com/user-attachments/assets/830c9535-895f-4e61-ac94-e7a1f5e5fcc4)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 8. Report post
![image](https://github.com/user-attachments/assets/83b942df-1ccb-4634-81fd-662a4df1e376)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 9. Like sends 
notifications to post owner
![image](https://github.com/user-attachments/assets/4fddc279-2cdf-435b-80a7-f35ac6c0f793)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 10. Like by a user
![image](https://github.com/user-attachments/assets/7d122927-55af-4703-86ba-0ba239c3a0f0)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 11. Share sends 
notifications to
![image](https://github.com/user-attachments/assets/f0e11c94-297a-4087-bff2-15ec543ac6ea)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 12. Share by a user
![image](https://github.com/user-attachments/assets/377e5c3e-3c13-48b5-9781-12aabb0069a5)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 13. User have 
interests
![image](https://github.com/user-attachments/assets/1476f6ae-4b86-4c69-8895-c16e1e201535)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 14. User have 
disinterests
![image](https://github.com/user-attachments/assets/cb2edb80-ea9b-440b-a019-b2f571aec91c)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 15. comment creation sends 
notifications to post owner
![image](https://github.com/user-attachments/assets/442ee3a5-f499-4f34-a636-c282dd9d591b)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 16. Report 
comment
![image](https://github.com/user-attachments/assets/86045a18-180b-4bd1-b707-9aed96644c46)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 17. Comment by a user
![image](https://github.com/user-attachments/assets/a9a73360-6aba-4b9c-9678-370533e2487f)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 18. Report user
![image](https://github.com/user-attachments/assets/eeee9749-ffd8-4c1f-9bb0-b8c7fa6f7218)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 19. User 
submits
Report
![image](https://github.com/user-attachments/assets/c8be45c1-a6ac-4453-8dc5-a3bf3525167d)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 20. Notification is sent to a User
![image](https://github.com/user-attachments/assets/d13ead0d-c57c-4947-8a4c-06fc60b9bce5)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 21. Users can 
block eachother
![image](https://github.com/user-attachments/assets/05d1920b-d427-4138-9d26-53823ead48c3)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 22. Users can follow eachother
![image](https://github.com/user-attachments/assets/0ef185bc-7e56-4508-a732-d7b5d8ee8ac1)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 23. User is notified when they get a follow
![image](https://github.com/user-attachments/assets/4062c6d6-94e0-46c9-85cb-b788a966ba97)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 24. Report have types based on community guidelines
![image](https://github.com/user-attachments/assets/8a103bcd-fbcb-40bf-bb2a-298bf943ba31)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 25. Users in a chat room
![image](https://github.com/user-attachments/assets/bfe54bef-8d15-4e91-9857-d54fcc19e1f4)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 26. Chat role references a Rank
![image](https://github.com/user-attachments/assets/30b08665-b637-47bc-864e-47ff057e4cb2)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 27. Report Chat Room
![image](https://github.com/user-attachments/assets/479b4e18-f767-4bb9-98fd-6a0ea338287d)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 28. User get a notification when their Chat Role is changed
![image](https://github.com/user-attachments/assets/880ff2dc-95ff-48ba-be06-5c1277fb5409)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 29. Chat request ( invite / kick )
![image](https://github.com/user-attachments/assets/8f212c99-101b-4e52-ad35-7c81937a4748)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 30. Sender and Receiver Users get notification to chat request creation/changes
![image](https://github.com/user-attachments/assets/724d6c2a-88de-4fa3-a701-1bbfc11f5794)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 31. User receive Chat Request
![image](https://github.com/user-attachments/assets/369832e9-38ab-41e1-8fba-b11ad61eb94b)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 32. User send Chat Request
![image](https://github.com/user-attachments/assets/3648345c-7012-4c42-aecd-41a3902f7518)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 33. Report Message
![image](https://github.com/user-attachments/assets/16bf3568-a9a8-4a8b-a91e-ba96bd2e81c9)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 34. User send message
![image](https://github.com/user-attachments/assets/b817c65e-c000-490b-ab34-9796c2cc40a8)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

## 35. Users in the chatroom receives a notification from a message in chatrooms they are in
![image](https://github.com/user-attachments/assets/e7d05ba3-5072-4c90-a6db-2f17c4d2c034)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||


## 36. Chat room has messages
![image](https://github.com/user-attachments/assets/b89c9b13-dd34-4102-8233-97f1be421eab)
<br>
**Explaination:**

**Updated changes:**
|Relation|Attribute|Foreign keys|
|-|-|-|
||||

# Translated Relations Result
| Relation    | Attribute                     | Foreign keys                                     |
|-------------|-------------------------------|--------------------------------------------------|
| Post        | post_id<br>user_id<br>post_content<br>timestamp<br>filter_content | user_id: User(user_id)                          |
| Follower    | user_id<br>follower_id<br>notify           | user_id: User(user_id)<br>follower_id: User(user_id) |
| Blocker     | blocker_id<br>blocked_id         | blocker_id: User(user_id)<br>blocked_id: User(user_id) |
| User        | user_id<br>username<br>email<br>password<br>user_name<br>birthday<br>bio<br>profile<br>header<br>color<br>language<br>filter_content |                                                 |
| UserChat    | user_id<br>chat_id               | user_id: User(user_id)<br>chat_id: ChatRoom(chat_id) |
|UserInterest|user_id<br>tag_id|user_id: User(user_id)<br>tag_id : Tag(tag_id)|
|UserDisinterest|user_id<br>tag_id|user_id: User(user_id)<br>tag_id : Tag(tag_id)|
| ChatRoom    | chat_id<br>chat_name<br>profile||
|ChatRequest|chatrequest_id<br>chat_id<br>sender<br>receiver<br>action<br>status|chat_id : ChatRoom(chat_id)<br>sender : User(user_id)<br>receiver : User(user_id)|
|ChatRole|chatrole_id<br>user_id<br>chatroom_id<br>chatrank_id|user_id : User(user_id)<br>chatroom_id : ChatRoom(chatroom_id)<br>chatrank_id : ChatRank(chatrank_id)|
|ChatRank|chatrank_id<br>allowed actions||
| Message     | message_id<br>user_id<br>chat_id<br>message_content<br>timestamp | user_id: User(user_id)<br>chat_id: ChatRoom(chat_id) |
| Comment     | comment_id<br>user_id<br>post_id<br>comment_content<br>timestamp | user_id: User(user_id)<br>post_id: Post(post_id) |
| Tag         | tag_id<br>tag_content            |                                                 |
| PostTag     | tag_id<br>post_id                | tag_id: Tag(tag_id)<br>post_id: Post(post_id)      |
| Like       | like_id<br>user_id<br>post_id<br>like_type      | user_id: User(user_id)<br>post_id: Post(post_id)   |
| Share      | share_id<br>user_id<br>post_id<br>share_type | post_id: Post(post_id)<br>user_id: User(user_id)   |
|ReportType|reporttype_id<br>reporttype_name<br>reporttype_content||
|Report|report_id<br>report_of<br>reporter_id<br>reporttype_id<br>report_content<br>is_justified|report_of : Class object User, Post, Comment, Chatroom, Message<br>reporter_id : User(user_id)<br>reporttype_id : ReportType(reporttype_id)|
|PostImage|postimage_id<br>post_id<br>image|post_id : Post(post_id)|
|Notification|notification_id<br>notification_of<br>receiver_id<br>is_read<br>timestamp|notification_of : Class object Follow, Like, Share, Post, Comment, Message, ChatRole, ChatRequest(receiver/sender is different)<br>receiver_id : User(user_id)|