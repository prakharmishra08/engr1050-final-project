# Cleaning report

Rows in: 128,069
Rows out: 125,567 (2,502 removed, 1.95%)
Make rate: 0.4530  (always predicting a miss scores 0.5470)
Games: 904

## Row rules

| Rule | Rows | Why |
| --- | --- | --- |
| Shot clock blank, game clock <= 24 s: filled with game clock seconds (flag SHOT_CLOCK_OFF=1) | 3,554 | Shot clock is turned off at the end of a period; blank is expected. |
| Shot clock blank with more than 24 s on the game clock: dropped | 2,013 | Tracking feed failure; true value unknown. |
| TOUCH_TIME < 0: dropped | 305 | A player cannot hold the ball for negative time. |
| TOUCH_TIME > 24 s: dropped | 4 | Longer than a full shot clock. |
| TOUCH_TIME = 0 but DRIBBLES > 0: dropped | 10 | Cannot dribble in zero time. |
| 3-pointer with SHOT_DIST < 20 ft: dropped | 111 | The line is 22 ft at the closest (corner); 2 ft allowed for measurement error. |
| 2-pointer with SHOT_DIST > 26 ft: dropped | 59 | The line is 23.75 ft at the top; 2 ft allowed for measurement error. |
| SHOT_CLOCK == 24.0: kept, flagged (SHOT_CLOCK_IS_24=1) | 3,807 | About twice as many as neighbouring values: mostly tip-ins right after a reset. Real but odd. |

## Columns dropped

| Column | Reason |
| --- | --- |
| SHOT_RESULT | Leakage: text copy of the target. |
| PTS | Leakage: 0 on every miss, 2 or 3 on every make. |
| W | Leakage: whether the team won the game, known only after the shot. |
| FINAL_MARGIN | Leakage: final score margin, known only after the shot. |
| MATCHUP | Text with the date and teams; not a usable number. |
| LOCATION | Replaced by LOCATION_HOME (1 = home). |
| GAME_CLOCK | Replaced by GAME_CLOCK_SEC. |
| CLOSEST_DEFENDER | Name; the player id is kept instead. |
| player_name | Name; the player id is kept instead. |

## Columns kept

GAME_ID, player_id, CLOSEST_DEFENDER_PLAYER_ID, PERIOD, GAME_CLOCK_SEC, SHOT_NUMBER, SHOT_CLOCK, SHOT_CLOCK_OFF, SHOT_CLOCK_IS_24, DRIBBLES, TOUCH_TIME, SHOT_DIST, PTS_TYPE, CLOSE_DEF_DIST, LOCATION_HOME, FGM
