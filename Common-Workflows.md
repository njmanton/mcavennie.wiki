There are three main workflows, all based around the concept of the _Week_

## Setting up Week

_Weeks_ need _Matches_ to be useful. Goalmine has 12 matches. Tipping usually has the 10 premier league games, but occasionally fewer. There will usually be some overlap between the games.

Matches are created and edited from the `/weeks/edit/:wid:` route (which renders the `matches/add` view, where `wid` is the week id. This page provides an add/edit form, which is submitted to `/matches/add` or `/matches/edit` as appropriate.

Teams and Leagues must exist before being used in Matches. They can be created from `/teams/add` and `/leagues/add` respectively. These forms use AJAX requests to `/teams/available/:fragment:` and `/leagues/available/:fragment:` to check for uniqueness of names. Teams and Leagues can be deleted by `DELETE /teams/:id:` etc., only if that team/league has no associated matches.

The admin will be informed if there are already 12 goalmine games existing for a given week.

Matches can be deleted by the `DELETE /matches/:mid:` endpoint, only if there are no existing predictions or bets for that match.

## During the week

During the week, _Users_ will be creating/editing _Predictions_/_Bets_ for each of the matches for that week. The deadline for each week is midday of Saturday, after which no editing is allowed.

When matches have been completed, `/admin/pending` shows a list of all Matches for that week without results. Admin _Users_ can submit a result from here to `POST /admin/match/result`. Submitting a match result runs a number of processes:

* find all Predictions/Bets for that Match and update the points (using `utils.calc` for goalmine) for those records.
* calls `Standing.updateTable` and `Place.updateTable`. These do equivalent tasks for goalmine and tipping. The standing/place records for each user in the relevant week are deleted, and new ones created reflecting the new scores and ordinal positions for each user in that week.
* _TODO_ Killer

## End of the week

The view `GET /weeks/:wid:` will check if the Week is ready to be finalised, and if so show a Admin-only button to complete that week. A Week is ready to be finalised if all the matches for that week have results, and it is not already set a complete. Clicking the button runs the `Week.finalise` method, which again runs a number of processes:

* Sets the Week `complete` attribute to '1'
* Loops through all goalmine players for that week, and adds a _Ledger_ record for -1 for each
* For all winners of goalmine that week, add another _Ledger_ record with prize money (75% of entries, split equally between winners)
* Add a _Ledger_ record for the goalmine pot (remaining 25%)
* _TODO_ Killer

