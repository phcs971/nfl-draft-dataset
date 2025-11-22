# NFL Draft Dataset

Merged dataset including NFL combine and draft data, NFL career data, and NCAA career data. 

It contains information about players' athleticism, draft details, and career statistics in both college and professional football from 1987 to 2024.

It is intended for use in sports analytics, player performance evaluation, and research on the transition from college to professional football.

## Dataset Structure

The dataset contains **59 columns** organized into the following categories:

### Basic Information (7 columns)
- `year` - NFL Combine year
- `name` - Player name
- `college` - College/university attended
- `pos` - Position played (detailed)
- `simple_pos` - Simplified position category
- `tag` - Player tag (name and college combined)
- `drafted` - Boolean indicating if player was drafted

### Physical Measurements (5 columns)
- `height` - Height in inches
- `weight` - Weight in pounds
- `hand_size` - Hand size in inches
- `arm_length` - Arm length in inches
- `wonderlic` - Wonderlic test score

### NFL Combine Performance (8 columns)
- `40_yard` - 40-yard dash time (seconds)
- `bench_press` - Bench press reps at 225 lbs
- `vert_leap` - Vertical leap (inches)
- `broad_jump` - Broad jump (inches)
- `shuttle` - 20-yard shuttle time (seconds)
- `3_cone` - 3-cone drill time (seconds)
- `60yd_shuttle` - 60-yard shuttle time (seconds)

### Draft Information (4 columns)
- `player_id` - Unique player identifier
- `draft_round` - Round in which player was drafted
- `draft_pick` - Overall pick number
- `team` - Team that drafted the player

### NFL Career Overview (6 columns)
- `year_max` - Last year played in NFL
- `age` - Age at draft/combine
- `all_pros_first_team` - Number of First-Team All-Pro selections
- `pro_bowls` - Number of Pro Bowl selections
- `years_as_primary_starter` - Years as primary starter
- `career_av` - Career Approximate Value
- `g` - Games played

### NFL Career Statistics - Passing (5 columns)
- `pass_cmp` - Pass completions
- `pass_att` - Pass attempts
- `pass_yds` - Passing yards
- `pass_td` - Passing touchdowns
- `pass_int` - Interceptions thrown

### NFL Career Statistics - Rushing (3 columns)
- `rush_att` - Rushing attempts
- `rush_yds` - Rushing yards
- `rush_td` - Rushing touchdowns

### NFL Career Statistics - Receiving (3 columns)
- `rec` - Receptions
- `rec_yds` - Receiving yards
- `rec_td` - Receiving touchdowns

### NFL Career Statistics - Defense (3 columns)
- `tackles_solo` - Solo tackles
- `def_int` - Defensive interceptions
- `sacks` - Sacks

### NCAA Career Information (3 columns)
- `college_id` - College identifier
- `college_link` - Link to college stats on Sports Reference
- `college_games` - Games played in college

### NCAA Career Statistics - Passing (4 columns)
- `college_pass_yds` - College passing yards
- `college_pass_td` - College passing touchdowns
- `college_pass_int` - College interceptions thrown
- `college_pass_cmp_pct` - College completion percentage

### NCAA Career Statistics - Offense (4 columns)
- `college_rush_yds` - College rushing yards
- `college_rush_td` - College rushing touchdowns
- `college_rec_yds` - College receiving yards
- `college_rec_td` - College receiving touchdowns

### NCAA Career Statistics - Defense (4 columns)
- `college_tackles` - College tackles
- `college_sacks` - College sacks
- `college_ints` - College interceptions
- `college_fumbles` - College fumbles recovered

**Note:** The dataset uses semicolon (`;`) as the delimiter. Missing values are represented as empty strings or NaN.

## Source

- [NFL Combine Data](https://nflcombineresults.com/nflcombinedata.php)
- [NFL Draft and Career Data](https://www.pro-football-reference.com/years/2024/draft.htm)
- [NCAA Career Data](https://www.sports-reference.com/cfb/)

