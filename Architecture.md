At the highest level, Goalmine is a Node/Express web app, using a MySQL database backend (through sequelize ORM) and handlebars to render pages.

The main database entities are Weeks, Matches, Teams, Leagues, Users, and Predictions/Bets.

## Weeks

For premier league versions (not World Cup/Euro editions), the game is centered around the concept of _Weeks_. Each week corresponds to a week in the premier league calendar (typically 40 over the course of a year). In goalmine, the player with the most points in a week is the winner, and gains a percentage of the entries for that week (£1/week). _Matches_ are always associated with particular weeks.

## Matches

The main unit of the game. Every _Match_ has two _Teams_, a _League_, and a _Week_. It may have more attributes depending on the games in which it's involved. Games (goalmine, tipping, killer) are denoted by bits (1,2,4) in the games field.

## Teams

Teams have a country id and an englishleague flag (for Killer)

## Leagues

Leagues represent the league/competition in which _Matches_ take place, and have a country id. _Matches_ belong to _Leagues_ (unless the Match is only for Killer)

## Users

Users represent the games' users and their login details. _Users_ have multiple _Predictions_, _Bets_ and _Kentries_ (Killer entries)

## Predictions/Bets

Predictions (goalmine) and Bets (tipping) are the users' main interactions with matches and the means of scoring points. Each _Match_ and _User_ have multiple _Predictions_, _Bets_

## Standings/Places

Standings and Places represent the leaderboards for each week of goalmine and tipping, respectively. These are torn down and rebuilt each time a match result is updated for a given week.