This is my attempt to write up the architecture and design of goalmine (all versions)

Goalmine is a web-based game for predicting football (soccer) scores. There are three different games, all running from the same site and using the same back-end database

1. **Goalmine**
The original game. Each week 12 games are selected and players predict the final score. The closer they get the more points they score. The match of the week and 'joker' match scores double points
2. **Tipping**
Only uses the Premier League games. Each week players are given a virtual £100 which they can split between 3-5 matches. Winnings are accumulated over the season
3. **Killer**
Like killer [pool](https://en.wikipedia.org/wiki/Killer_(pool)), players have three lives and each week must pick an English League game and predict the outcome (home win, away win, draw). Get it wrong and lose a life, the last person standing is the winner 
