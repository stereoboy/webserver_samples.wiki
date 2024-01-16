## References
* MongoDB Official Docs
  * https://www.mongodb.com/docs/manual/reference/command/
* Korean Article Shell Command
  * https://hayden-archive.tistory.com/382

* https://www.mongodb.com/docs/manual/reference/method/
* https://www.mongodb.com/docs/v3.6/reference/mongo-shell/
## Simple Command Mongo Shell
* Reference
  * https://cinema4dr12.tistory.com/735
* drop (reset) the used database

  ```
  > show dbs
  admin       0.000GB
  config      0.000GB
  kakao-talk  0.000GB
  local       0.000GB
  > use kakao-talk
  switched to db kakao-talk
  > db.dropDatabase()
  { "dropped" : "kakao-talk", "ok" : 1 }
  > ls
  [native code]
  > show dbs
  
  ```
* show db entries
  ```
  > show dbs
  admin       0.000GB
  config      0.000GB
  kakao-talk  0.000GB
  local       0.000GB
  > use kakao-talk
  switched to db kakao-talk
  > show collections
  chats
  users
  > db.users
  kakao-talk.users
  > db.users.find()
  { "_id" : ObjectId("658143474a641c80a368255e"), "name" : "test", "token" : "a4ZsjTNKPJ2j3P2CAAAf", "online" : true, "__v" : 0 }
  { "_id" : ObjectId("658144e481906e6c5837f634"), "name" : "test2", "token" : "3VHGKP3HpMDttgmaAAAj", "online" : true, "__v" : 0 }
  { "_id" : ObjectId("6581a53381906e6c5837f64a"), "name" : "user2", "token" : "4OSg7IyLjXv0Zb6CAAAH", "online" : false, "__v" : 0 }
  { "_id" : ObjectId("6581a53881906e6c5837f64d"), "name" : "user1", "token" : "I2Cy_OFn2smVhr5vAAAD", "online" : true, "__v" : 0 }
  { "_id" : ObjectId("6581a7a2f5716fc605ff9997"), "name" : "user", "token" : "q4wR0NqdmJzu_a_pAAAR", "online" : true, "__v" : 0 }
  { "_id" : ObjectId("6581a871f5716fc605ff99c4"), "name" : "user3", "token" : "-K0CVyquj6GLVzl9AAAZ", "online" : true, "__v" : 0 }
  > db.chats.find()
  { "_id" : ObjectId("6581444f81906e6c5837f613"), "chat" : "test message", "user" : { "id" : ObjectId("658143474a641c80a368255e"), "name" : "test" }, "__v" : 0 }
  { "_id" : ObjectId("6581450f81906e6c5837f645"), "chat" : "test message", "user" : { "id" : ObjectId("658143474a641c80a368255e"), "name" : "test" }, "__v" : 0 }
  { "_id" : ObjectId("6581a53e81906e6c5837f650"), "chat" : "message", "user" : { "id" : ObjectId("6581a53881906e6c5837f64d"), "name" : "user1" }, "__v" : 0 }
  ```