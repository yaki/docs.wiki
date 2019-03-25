method:POST<br>
endpoint:/question

リクエストJSON
```
{
  "question": "好きな色は？",
  "answer": "水色",
  "nextUserId": 123123123123
}
```

レスポンスJSON
```
{
  "errorMsg": "",
  "response": {
    "question": {
      "id": 1,
      "text": "好きな色は？",
      "imgPath": "img/1.png",
      "createdUserId": 107317621,
      "createdAt": "2019-03-25T17:34:52+09:00"
    },
    "answers": [
      {
        "answer": {
          "id": 1,
          "questionId": 1,
          "answerUserId": 107317621,
          "answerNo": 1,
          "text": "水色",
          "answerFlg": true,
          "createdUserId": 107317621,
          "createdAt": "2019-03-25T17:34:52+09:00",
          "updatedUserId": 107317621,
          "updatedAt": "2019-03-25T17:34:52+09:00"
        },
        "userData": null
      }
    ],
    "lastAnswerNo": 1
  }
}
```