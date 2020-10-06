| HTTP Method | URI Path       | Description                    | Input     | Output               |
|-------------|----------------|--------------------------------|-----------|----------------------|
| GET         | /predictWinner | Predicts the winner of a match | Game game | Double winPercentage |

``` 
Game: {  
    String[] teamOne,  //List of 5 champion names
    String[] teamTwo,  //List of 5 champion names
    Rank rank  //Rank the game is being played in
}
```
```
Enum Rank: {  
    Iron, Bronze, Silver, Gold, Platinum, Diamond, Challenger
}
```
