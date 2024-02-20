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
* drop (reset) DB
  ```
  $ mongo
  MongoDB shell version v3.6.8
  connecting to: mongodb://127.0.0.1:27017
  Implicit session: session { "id" : UUID("b1d5c48f-6771-4ae7-9648-33951ad876a9") }
  MongoDB server version: 3.6.8
  Server has startup warnings:
  2023-12-26T09:05:28.550+0900 I STORAGE  [initandlisten]
  2023-12-26T09:05:28.550+0900 I STORAGE  [initandlisten] ** WARNING: Using the XFS filesystem is strongly recommended with the WiredTiger storage engine
  2023-12-26T09:05:28.550+0900 I STORAGE  [initandlisten] **          See http://dochub.mongodb.org/core/prodnotes-filesystem
  2023-12-26T09:05:29.175+0900 I CONTROL  [initandlisten]
  2023-12-26T09:05:29.175+0900 I CONTROL  [initandlisten] ** WARNING: Access control is not enabled for the database.
  2023-12-26T09:05:29.175+0900 I CONTROL  [initandlisten] **          Read and write access to data and configuration is unrestricted.
  2023-12-26T09:05:29.175+0900 I CONTROL  [initandlisten]
  > show db
  2023-12-26T23:14:03.720+0900 E QUERY    [thread1] Error: don't know how to show [db] :
  shellHelper.show@src/mongo/shell/utils.js:997:11
  shellHelper@src/mongo/shell/utils.js:750:15
  @(shellhelp2):1:1
  > show dbs
  admin                 0.000GB
  config                0.000GB
  local                 0.000GB
  nesfr_command_center  0.000GB
  > use nesfr_command_center
  switched to db nesfr_command_center
  > db.getCollectionNames()
  [ "agents", "controllers", "users" ]
  > db.agents.drop()
  true
  > db.getCollectionNames()
  [ "controllers", "users" ]
  > db.dropDatabase()
  { "dropped" : "nesfr_command_center", "ok" : 1 }
  >
  ```