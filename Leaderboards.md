Flox also offers leaderboards (on top of all this other shtuff). Leaderboards must be set up in the Flox control panel. A single player can only have one score per leaderboard, so if they submit a better score than their previous one, then their old score is overwritten.

### **Submit Scores** ###

```gml
flox_leaderboard_post(String leaderboardID, Real score, String name)
```

Posts a score for the current user on the given leaderboard. The name parameter can be used to tie the users name to the score.

**Parameters:**

* **leaderboardID** The leaderboard to post the score to
* **score** The value of the score to post
* **name** The name of the player submitting the score

### **Loading Scores** ###

```gml
flox_leaderboard_load(String leaderboardID, String timeScope | List playerIds, 
    Script(List scores) onComplete,
    Script(String error, Real httpStatus) onError)
```

Loads all scores on a leaderboard in the given constraints. You may either specify a timescope (**fx_today**, **fx_this_week**, **fx_all_time**) or you can specify a ds_list of player ids that will be selected from the leaderboard. The scores list is a ds_list of ds_maps, similar to a json object.

**Parameters:**

* **leaderboardID** The id of the leaderboard to load
* **timeScope** The timespan in which the loaded scores will be loaded - **fx_today, fx_this_week, fx_all_time**
* **playerIds** A list of player ids to load
* **onComplete** The script to call when the leaderboard is loaded successfully
* **onError** The script to call when the leaderboard fails to load

The score maps contain five properties, "playerId", "playerName", "value", "date" and "country". The following code will loop over all the scores returned passed to an onComplete script.

```gml
var scores = argument0;
var nScores = ds_list_size(scores);
for (var i = 0; i < nScores; i++) {
    var score = ds_list_find_value(scores,i);
    var playerId = ds_map_find_value(score,"playerId");
    var playerName = ds_map_find_value(score,"playerName");
    var value = ds_map_find_value(score,"value");
    var date = ds_map_find_value(score,"date");
    var country = ds_map_find_value(score,"country");
}
```