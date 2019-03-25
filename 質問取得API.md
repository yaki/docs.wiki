#### method
GET
#### endpoint
/question/:questionId

#### リクエストJSON
```
なし
```

#### レスポンスJSON
```
{
  "errorMsg": "",
  "response": {
    "id": 1,
    "text": "好きな色は？",
    "imgPath": "img/1.png",
    "createdUserId": xxxxxxxxxxx,
    "createdAt": "2019-03-25T17:34:53+09:00"
  }
}
```

#### 備考
回答するべき人じゃない人が叩くと403エラーを返す