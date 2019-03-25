#### method
GET
#### endpoint
/questions

#### リクエストJSON
```
なし
```

#### レスポンスJSON
```
{
  "errorMsg": "",
  "response": {
    "answered": [
      {
        "questionId": 2,
        "answerNo": 2,
        "questionText": "好きな食べものは？",
        "userData": {
          "id": xxxxxxxxxxxx,
          "screenName": "xxxxxxxxxxxx",
          "name": "xxxxxxxxxxxx",
          "profileImageURL": "http://xxx.com/xxxx.jpg"
        }
      }
    ],
    "unAnswered": [
      {
        "questionId": 1,
        "answerNo": 3,
        "questionText": "好きな色は？",
        "userData": {
          "id": xxxxxxxxxxxx,
          "screenName": "xxxxxxxxxxxx",
          "name": "xxxxxxxxxxxx",
          "profileImageURL": "http://xxx.com/xxxx.jpg"
        }
      }
    ],
    "myQuestion": [
      {
        "questionId": 3,
        "answerNo": 1,
        "questionText": "好きなアーティストは？",
        "userData": {
          "id": xxxxxxxxxxxx,
          "screenName": "xxxxxxxxxxxx",
          "name": "xxxxxxxxxxxx",
          "profileImageURL": "http://xxx.com/xxxx.jpg"
        }
      }
    ]
  }
}
```

#### 備考
- answered解答済み
- unAnswered未回答
- myQuestion自分が作った解答