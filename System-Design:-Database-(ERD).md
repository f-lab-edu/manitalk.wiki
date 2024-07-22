<br>

### ERD

![마니톡(Manitalk)](https://github.com/user-attachments/assets/e0e20e8e-a7be-4180-9b3e-b9d264d1bd8c)

<br>

### 채팅 이력, 캐시 데이터

- 메시지(채팅 이력) 데이터: MongoDB
    - **Collection: messages**
    ```json
    {
        "_id": ObjectId("615e4f458d51a7f6db37c8b1"),
        "requestId": message1,
        "roomId": 1, // rooms.id
        "userId": 1, // users.id
        "type": "T", // T: text, F: file
        "content": "안녕, 반가워!",
        "timestamp": ISODate("2024-05-23T08:30:00Z")
    }
    ```
<br>

- 캐시 데이터: Redis
    ```
    key: `missoin:{user_room_id}`
    value: `"고마워"`
    ```
    ```
    key: `meta:missionCount`
    value: 10
    ```
<br>