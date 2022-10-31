# Double elimination format

The format used for the tournaments is double elimination knockout. Losing once drops the player to the Loser Bracket, losing in the Loser Bracket drops the player out of the tournament.

## Winner Bracket

The logic for the Winner Brackets(WB) is fairly simple. At each round of the winner bracket, the winners from the preceding round face each other :  
if `x` is the total amount of matches in the current round and `P` is the previous round, each match is decided with this formula
```js
for (i = 0; i < x; i++){
match[i].leftPlayer = P.match[i * 2].winner;
match[i].rightPlayer = P.match[i * 2 + 1].winner;
}
```

of course this doesn't apply to the first round since there is no previous round to pick the players from. Matches for the first round are instead seeded randomly.

## Loser Bracket

Wikipedia: "each round of the L bracket is conducted in two stages; a minor stage followed by a major stage. Both contain the same number of matches [...] If the minor stage of an L bracket round contains N matches, it will produce N winners. Meanwhile, the N matches in the corresponding round of the W bracket will produce N losers. These 2N competitors will then pair off in the N matches of the corresponding major stage of the L bracket."

### Minor Stage
The minor Stage logic is the same as the WB logic: winners of the previous Loser Bracket(LB) round face each other with the WB formula.

### Major Stage
The major stage logic is way more complicated. Here, losers from the WB face off against Winners from the previous Minor LB. These losers from the WB are mapped in the loser bracket using a "Link function", for which there is no standard for. Our goal here is to preserve the higher seed advantage while trying to prevent rematches for the longest amount of rounds possible. To achieve this, we alternate 4 different mapping methods for each Major round:

#### Method 1 (for Major 1, 5, 9... etc)
reverse sort:  
if `PW` is the previous WB round, `PL` is the previous LB round, `x` is the number of matches in `PW` - 1, and `y` is the number of matches in the current round. Matches follow this formula:
```js
for (i = 0; i < y; i++){
match[i].leftPlayer = PW[x - i].loser
match[i].rightPlayer = PL[i].winner
}
```

#### Method 2 (for Major 2, 6, 10... etc)
reverse split sort:  
similar to Method 1 but we split the matches in the middle:
if `PW` is the previous WB round, `PL` is the previous LB round, `x` is the number of matches in `PW`, and `y` is the number of matches in the current round **DIVIDED BY 2**. Matches follow this formula:
```js
let j = x / 2 - 1
let i = 0;
for (; i < y / 2; i++){
match[i].leftPlayer = PW[j - i].loser
match[i].rightPlayer = PL[i].winner
}
j = x - 1 + i;
for (; i < y; i++){
match[i].leftPlayer = PW[j - i].loser
match[i].rightPlayer = PL[i].winner
}
```

#### Method 3 (for Major 3, 7, 11... etc)
normal split sort:  
Similar to method 2, but the order is not reversed. if `PW` is the previous WB round, `PL` is the previous LB round, `x` is the number of matches in `PW`, and `y` is the number of matches in the current round **DIVIDED BY 2**. Matches follow this formula:
```js
let j = x / 2
let i = 0;
for (; i < y / 2; i++){
match[i].leftPlayer = PW[j + i].loser
match[i].rightPlayer = PL[i].winner
}
for (; i < y; i++){
match[i].leftPlayer = PW[i - j].loser
match[i].rightPlayer = PL[i].winner
}
```

#### Method 4 (for Major 4, 8, 12... etc)
normal sort:  
Similar to method 1 but the order is not reversed. if `PW` is the previous WB round, `PL` is the previous LB round, and `y` is the number of matches in the current round. Matches follow this formula:
```js
for (i = 0; i < y; i++){
match[i].leftPlayer = PW[i].loser
match[i].rightPlayer = PL[i].winner
}
```

## Exception Rounds
### Round 1
first WB round is just seeded randomly

### First LB Round
Since no player can be eliminated after the first WB round, LB round 1 will only have the loser's from WB1 facing off against each other (using the WB formula, having the losers instead of the winners).

### GRAND FINALS
The grand finals right player is the winner of the Loser Bracket's finals

# Conducting the tournament
the first round is of course the first winner bracket round, followed by the first loser bracket round. After that the order is `Next WinnerBracket Round` -> `Next Major LoserBracket Round` -> `Next Minor LoserBracket` until the Loser bracket finals are reached, then the Grand finals are played.

This Method is compatible with Challonge's system and should give you the same matches, as long as you set the BYES as actual players in Challonge.

# Generating the tournament
We need the number of players to be a power of 2. If our current number of players does not meet this criteria, we fill the remaining places until the next power of 2 by `BYES`. `BYES` occupy the lowest seeds so that they are out faster. `BYES` cannot win matches, unless they face off against another `BYE`.