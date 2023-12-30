```text
Group
+ id: uuid

Player
+ id: uuid
+ name: string
+ initials: string
+ color: string
+ groupId: uuid

Game
+ id: uuid
+ name: string

GameRecord
+ id: uuid
+ gameId: uuid
+ dateTime: string
+ notes: string

GameScore
+ id: uuid
+ playerId: uuid
+ gameRecordId: uuid
+ score: float
```

* Each `GameRecord` should have `GameScore` entries equal to the number of players in the group
* Sometimes two players can have the same *score*
* Add meta-fields to each entity? `createdAt`, `modifiedAt`, `deletedAt`