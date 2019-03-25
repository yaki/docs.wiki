#### method
POST

#### endpoint
/question

#### リクエストJSON
```
{
  "question": "好きな色は？",
  "answer": "水色",
  "nextUserId": xxxxxxxxxxxxxxxx
}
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
      "createdUserId": xxxxxxxxxxxxxxxx,
      "createdAt": "2019-03-25T17:34:52+09:00"
    },
    "answers": [
      {
        "answer": {
          "id": 1,
          "questionId": 1,
          "answerUserId": xxxxxxxxxxxxxxxx,
          "answerNo": 1,
          "text": "水色",
          "answerFlg": true,
          "createdUserId": xxxxxxxxxxxxxxxx,
          "createdAt": "2019-03-25T17:34:52+09:00",
          "updatedUserId": xxxxxxxxxxxxxxxx,
          "updatedAt": "2019-03-25T17:34:52+09:00"
        },
        "userData": null
      }
    ],
    "lastAnswerNo": 1
  }
}
```