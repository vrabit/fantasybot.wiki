## 🧰 Config Commands

- Setup commands let you define specific channels for bot features.

| Command                     | Description                                          | Inputs                                                         |
|-----------------------------|------------------------------------------------------|----------------------------------------------------------------|
| `/set_news`                 | Set the current channel as the news channel          | –                                                              |
| `/set_slap_channel`         | Set the current channel as the slap channel          | –                                                              |
| `/set_transactions_channel` | Set the current channel as the transactions channel  | –                                                              |


- Use the `/store_player_info` command to fetch and store Yahoo player data (names & IDs) as a JSON file. 
- Then run `/create_player_csv` to convert the cached data into a CSV. 
- These must be run in order.

| Command                     | Description                                          | Inputs                                                         |
|-----------------------------|------------------------------------------------------|----------------------------------------------------------------|
| `/store_player_info`        | Pull/Store yahoo_name, yahoo_id in dict, in batches  | –                                                              |
| `/create_player_csv`        | Create player_ids.csv for league from dict           | –                                                              |

---

## ✨ Fantasy Commands
| Command             | Description                                          | Input                                                                  |
| ------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------- |
| `/week_chump`       | Loser of the specified week                          | `week: int`                                                            |
| `/chump`            | Loser of the current week                            | –                                                                      |
| `/week_mvp`         | MVP of the specified week                            | `week: int`                                                            |
| `/mvp`              | MVP of the current week                              | –                                                                      |
| `/week_matchups`    | Matchups of the specified week                       | `week: int`                                                            |
| `/matchups`         | Matchups of the current week                         | –                                                                      |
| `/leaderboard`      | Fantasy leaderboard                                  | –                                                                      |
| `/most_points`      | Standings by most points                             | –                                                                      |
| `/points_against`   | Standings by points against                          | –                                                                      |
| `/recap`            | Last week's recap                                    | –                                                                      |
| `/player_stats`     | NFL player details                                   | `player_name: str`                                                     |
| `/slap`             | Slap a user. Loser = Chump, Denier = Coward          | `discord_user: discord.User`                                           |
| `/trade_send`       | Add player to sender side for trade                  | `player: str`                                                          |
| `/trade_receive`    | Add player to receiver side for trade                | `player: str`                                                          |
| `/compare_value`    | Evaluate trade value                                 | –                                                                      |
| `/clear_trade`      | Clear your current trade proposals                   | –                                                                      |
 
---

## 🛠️ Utility Commands

- Use `/fantasy_info` to list all fantasy teams in the current league along with their unique team_id.

- Players can bind themselves with `/bind <team_id>`, linking their Discord ID to their Yahoo team.

- Admins can bind others using `/bind_other @user <team_id>` to correctly reference their fantasy team (and future commands)
     - Allowing commands like `/slap @user` (and future commands)

| Command             | Description                                          | Inputs                                                                 |
|---------------------|------------------------------------------------------|------------------------------------------------------------------------|
| `/fantasy_info`     | Lists Team IDs                                       | –                                                                      |
| `/bind`             | Bind Team ID to current Discord ID                   | `Yahoo team ID`: *int*                                                 |
| `/bind_other`       | Bind Team ID to a specified Discord user             | `Tagged Discord User`: *discord.User*, `Yahoo team ID`: *int*          |
| `/info`             | Lists Team IDs and Discord Tags Bindings             | –                                                                      |

