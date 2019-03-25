#### method
GET
#### endpoint
/relay/:questionId

#### リクエストJSON
```
なし
```

#### レスポンスJSON
```
{
  "errorMsg": "",
  "response": {
    "question": {
      "id": 1,
      "text": "好きな色は？",
      "imgPath": "img/1.png",
      "createdUserId": xxxxxxxxx,
      "createdAt": "2019-03-25T17:34:53+09:00"
    },
    "answers": [
      {
        "answer": {
          "id": 3,
          "questionId": 1,
          "answerUserId": xxxxxxxxx,
          "answerNo": 3,
          "text": "",
          "answerFlg": false,
          "createdUserId": xxxxxxxxx,
          "createdAt": "2019-03-25T17:40:54+09:00",
          "updatedUserId": xxxxxxxxx,
          "updatedAt": "2019-03-25T17:40:54+09:00"
        },
        "userData": {
          "id": xxxxxxxxx,
          "screenName": "xxxxxxxxx",
          "name": "xxxxxxxxx",
          "profileImageURL": "http://xxx.com/xxxx.jpg"
        }
      },
      {
        "answer": {
          "id": 2,
          "questionId": 1,
          "answerUserId": xxxxxxxxx,
          "answerNo": 2,
          "text": "名古屋レッド",
          "answerFlg": true,
          "createdUserId": xxxxxxxxx,
          "createdAt": "2019-03-25T17:34:53+09:00",
          "updatedUserId": xxxxxxxxx,
          "updatedAt": "2019-03-25T17:40:54+09:00"
        },
        "userData": {
          "id": xxxxxxxxx,
          "screenName": "xxxxxxxxx",
          "name": "xxxxxxxxx",
          "profileImageURL": "http://xxx.com/xxxx.jpg"
        }
      },
      {
        "answer": {
          "id": 1,
          "questionId": 1,
          "answerUserId": xxxxxxxxx,
          "answerNo": 1,
          "text": "水色",
          "answerFlg": true,
          "createdUserId": xxxxxxxxx,
          "createdAt": "2019-03-25T17:34:53+09:00",
          "updatedUserId": xxxxxxxxx,
          "updatedAt": "2019-03-25T17:34:53+09:00"
        },
        "userData": {
          "id": xxxxxxxxx,
          "screenName": "xxxxxxxxx",
          "name": "xxxxxxxxx",
          "profileImageURL": "http://xxx.com/xxxx.jpg"
        }
      }
    ],
    "lastAnswerNo": 3
  }
}
```