| HTTP Method | URI Path       | Description                    | Input     | Output               |
|-------------|----------------|--------------------------------|-----------|----------------------|
| GET         | /predictWinner | Predicts the winner of a match | Game game | Double winPercentage |

``` 
Game: {  
    String[] teamOne,  
    String[] teamTwo,  
    String rank  
}
```