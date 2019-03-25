#### method
POST

#### endpoint
/answer

#### リクエストJSON
```
{
  "questionId": 1,
  "answer": "水色",
  "nextUserId": xxxxxxxxxxxxxxxx
}
```

#### レスポンスJSON
```
{
  "errorMsg": "",
  "response": {
    "id": 3,
    "questionId": 1,
    "answerUserId": xxxxxxxxxxxxxxxx,
    "answerNo": 3,
    "text": "",
    "answerFlg": false,
    "createdUserId": xxxxxxxxxxxxxxxx,
    "createdAt": "2019-03-25T17:40:54+09:00",
    "updatedUserId": xxxxxxxxxxxxxxxx,
    "updatedAt": "2019-03-25T17:40:54+09:00"
  }
}
```