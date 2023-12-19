```text
Group
+ id: uuid
+ players: Player[]

Player
+ id: uuid
+ name: string
+ color: string

Game
+ id: uuid
+ name: string

GameScore
+ id: uuid
+ gameId: uuid
+ dateTime: string
+ notes: string
+ points: ??? - comma separated list of player ids with points? playerId:points,playerId:points
```