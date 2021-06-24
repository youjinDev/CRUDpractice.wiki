# 📂 TIL 기록

## 1일차

- 다음과 같은 에러가 떴을 때 `$ git push origin +main` : remote에 강제로 push하기
   - `! [rejected] main-> main(fetch first) error: failed to push some refs to '깃헙 주소'`

- express의 작동방식
   - express는 node기반 환경에서 작동하는 프레임워크
   - 다음과 같이 실행
```javaScript
const express = require("express");
const app = express();
app.get('/', (req, res) => res.send('클라이언트에게 보내는 response')); //클라이언트가 GET방식으로 root url에 요청시 send()를 통해 응답함!
app.listen(3001, () => console.log('서버는 localhost:3001에서 대기중...'));
```

- Node와 MySQL연동
   - `createConnection` 메소드의 인자로 전달되는 객체에 연동할 DB정보를 입력해야한다.
```javascript
const mysql = require("mysql");
const db = mysql.createConnection({
  host: "localhost",
  port: "3306",
  user: "root",
  password: "자신의 mysql 비밀번호",
  database: "crudtest",
});
```
   - `query` 메소드를 이용해서 CRUD를 조작한다
```javascript
const sqlInsert =
    "INSERT INTO movie_reviews (movieName, movieReview) VALUES ('inception', 'goooooooooood');";
  db.query(sqlInsert, (err, result) => {
    if (err) throw err;
    res.send("run run run~");
  });
```
- Node와 MySQL 연동시 에러🤦‍♀️
```
Error: ER_NOT_SUPPORTED_AUTH_MODE: Client does not support authentication protocol requested by server; consider upgrading MySQL client
```
⛏ **fix** ⛏ : mysql의 installer에서 server > reconfigure > Auth 설정에서 legacy로 설정을 바꾸었더니 해결되었다. 무슨 원리인지는 모르겠다...


