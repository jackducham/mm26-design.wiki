When you defeat an enemy or another player, you gain experience points. If you collect enough experience points, you level up! Fighting monsters and players that are close to you in level will grant the most experience. If an enemy is much stronger or much weaker than you are, the experience reward will be much lower. The experience you gain is as follows:
```
exp_multiplier = player_level / (player_level + level_difference)
exp_gain = 10 * (enemy_level * exp_multiplier)
```

Attaining higher levels doesn't grant you any increased abilities, but it should help you gauge where to best spend your time.

The experience needed to advance to the next level can be calculated with `100 * player_level`