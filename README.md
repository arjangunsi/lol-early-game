**By Arjan Gunsi and Rishab Kamalesh**

An analysis of every professional League of Legends game played in 2022, for DSC 80 at UC San Diego.

---

## Introduction

In professional League of Legends, analysts and fans constantly argue about whether games are decided in the first 15 minutes or whether comebacks are realistic. If an early lead almost always turns into a win, early-game strategy and drafting matter most; if not, late-game decision making matters more. There's a second debate too: teams that get to choose a side almost always pick blue. Does blue side actually help?

This project uses the 2022 match data from [Oracle's Elixir](https://oracleselixir.com/tools/downloads), which covers **12,519 professional games** across dozens of leagues. The raw dataset has **150,228 rows**: each game has 12 rows, one for each of the 10 players and one summary row for each team.

**Our question: How much does a team's position at 15 minutes (gold, experience, kills and early objectives) decide whether it wins, and does starting on the blue side give teams an advantage?**

The columns most relevant to our question (from the team rows) are:

| Column | Description |
|---|---|
| `gameid` | Unique identifier for each game |
| `league` | League or tournament the game was played in (e.g. LCK, LPL) |
| `side` | Which side of the map the team started on (Blue or Red) |
| `result` | Whether the team won (True) or lost (False) |
| `gamelength` | Length of the game in seconds |
| `golddiffat15` | Team's gold minus opponent's gold at 15 minutes |
| `xpdiffat15` | Team's experience minus opponent's experience at 15 minutes |
| `csdiffat15` | Team's creep score (minions and monsters killed) minus opponent's at 15 minutes |
| `killsat15`, `deathsat15` | Team's kills and deaths by 15 minutes |
| `firstblood`, `firstdragon` | Whether the team got the first kill / first dragon of the game |
| `datacompleteness` | Whether the game has complete or only partial statistics |

---

## Data Cleaning and Exploratory Data Analysis

### Data cleaning

1. **Kept only team rows.** Every game has 10 player rows and 2 team summary rows (`position == 'team'`). Since our question is about teams, we kept only the 25,038 team rows. Mixing in player rows would count every statistic many times.
2. **Converted 0/1 columns to booleans.** `result`, `playoffs`, `firstblood` and `firstdragon` are stored as 0/1 numbers, but they're really True/False. We mapped them so that missing values stay missing instead of silently becoming False.
3. **Converted game length to minutes**, since minutes are easier to interpret than seconds.
4. **Added `total_kills`** (kills by both teams) and **`kills_per_min`** (total kills divided by game length) to measure how action-packed a game is.
5. **Kept one row per game for game-level questions.** Both team rows of a game share the same length and total kills, and their results are always opposite. For questions about games (like whether blue side wins more), we use only the blue side row so each game counts once.

We did not fill in the missing 15-minute statistics. They're missing for entire leagues (see [Assessment of Missingness](#assessment-of-missingness)), so any imputed value would be invented rather than estimated.

Here are the first rows of the cleaned data (a subset of columns):

| gameid                | league   | side   | result   |   gamelength_min |   golddiffat15 |   xpdiffat15 | firstdragon   |
|:----------------------|:---------|:-------|:---------|-----------------:|---------------:|-------------:|:--------------|
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | False    |            28.55 |            107 |        -1617 | False         |
| ESPORTSTMNT01_2690210 | LCKC     | Red    | True     |            28.55 |           -107 |         1617 | True          |
| ESPORTSTMNT01_2690219 | LCKC     | Blue   | False    |            35.23 |          -1763 |         -906 | False         |
| ESPORTSTMNT01_2690219 | LCKC     | Red    | True     |            35.23 |           1763 |          906 | True          |
| 8401-8401_game_1      | LPL      | Blue   | True     |            22.75 |            nan |          nan | False         |

### Univariate analysis

<iframe src="assets/gamelength-hist.html" width="800" height="600" frameborder="0"></iframe>

Game lengths are roughly bell-shaped and slightly right-skewed, centered around 31 minutes, with a few games running past 45 minutes.

<iframe src="assets/golddiff15-hist.html" width="800" height="600" frameborder="0"></iframe>

The 15-minute gold difference is centered near 0, but its spread is wide (a standard deviation of about 3,200 gold), so many games already have a clear leader by 15 minutes.

### Bivariate analysis

<iframe src="assets/golddiff15-by-result.html" width="800" height="600" frameborder="0"></iframe>

Winning teams had a much larger 15-minute gold difference: the median winner was about 1,550 gold ahead at 15 minutes. Overall, teams that were ahead in gold at 15 minutes won **74.2%** of their games.

<iframe src="assets/winrate-by-firstdragon.html" width="800" height="600" frameborder="0"></iframe>

Teams that took the first dragon won 57.8% of the time, compared to 42.2% for teams that didn't, so even a single early objective is associated with a noticeable edge.

### Interesting aggregates

The 5 most and 5 least action-packed leagues (among leagues with at least 100 games), measured by kills per minute:

| league          |   games |   avg_length_min |   avg_total_kills |   kills_per_min |   blue_win_rate |
|:----------------|--------:|-----------------:|------------------:|----------------:|----------------:|
| UPL             |     403 |           28.604 |            38.7   |           1.365 |           0.551 |
| NLC Aurora Open |     139 |           30.548 |            35.302 |           1.175 |           0.554 |
| PGC             |     563 |           29.907 |            34.476 |           1.167 |           0.536 |
| PRMP            |     133 |           29.415 |            33.173 |           1.146 |           0.429 |
| LAS             |     224 |           30.188 |            31.112 |           1.054 |           0.5   |
| LLA             |     187 |           33.159 |            26.561 |           0.805 |           0.492 |
| LEC             |     243 |           33.221 |            26.51  |           0.805 |           0.535 |
| LJL             |     215 |           32.022 |            24.284 |           0.779 |           0.516 |
| LCS             |     306 |           33.026 |            23.99  |           0.734 |           0.493 |
| LCK             |     467 |           33.668 |            23.12  |           0.701 |           0.507 |

The fastest leagues are mostly lower-tier regional leagues, while the major leagues (LEC, LCS and especially LCK) are the slowest and lowest-scoring. Games in the LCK, often considered the strongest league, have about half as many kills per minute as UPL games. Top teams appear to play more carefully and fight less.

Win rate by side and by first dragon:

| side   |   No first dragon |   First dragon |
|:-------|------------------:|---------------:|
| Blue   |             0.454 |          0.626 |
| Red    |             0.374 |          0.546 |

Taking the first dragon raises win rate on both sides, and blue side wins more often whether or not it took the first dragon. That motivated our hypothesis test below.

---

## Assessment of Missingness

### NMAR analysis

We believe `ban5` (each team's fifth champion ban) is likely **NMAR**. A missing ban usually isn't a recording error: teams can choose not to ban, or let the timer run out. So whether `ban5` is missing depends on the unrecorded ban decision itself, not on another column in the dataset. If we could get draft logs recording whether each team skipped its ban on purpose or timed out, that information would explain the missingness, and `ban5` would then be MAR.

### Missingness dependency

We analyzed the missingness of `golddiffat15`, which is missing for about 15% of team rows. Both team rows of a game are always missing together, so we tested on one row per game. We ran permutation tests that shuffle the missingness indicator, using the total variation distance (TVD) for categorical columns and the absolute difference in means for numerical ones, at a 0.05 significance level.

- **League: depends.** Observed TVD = 0.993, p-value < 0.001. The missingness of `golddiffat15` depends on `league`. This matches how the data is collected: Oracle's Elixir only gets partial statistics for some leagues, mainly the Chinese LPL and LDL, so every one of their games is missing 15-minute stats.
- **Result: does not depend.** Observed TVD = 0.013, p-value = 0.285. We fail to reject the null; whether 15-minute data is missing doesn't appear to be related to which side won.

<iframe src="assets/missingness-league.html" width="800" height="600" frameborder="0"></iframe>

The LPL and LDL make up over 90% of the games with missing 15-minute data, but none of the games with complete data.

<iframe src="assets/missingness-league-tvd.html" width="800" height="600" frameborder="0"></iframe>

The observed TVD is far beyond anything the permutation test produced by chance.

Because the missingness depends on league, our 15-minute analysis describes the leagues that report full data. Its conclusions shouldn't be applied to the Chinese leagues without caution.

---

## Hypothesis Testing

Does starting on blue side give teams an advantage?

- **Null hypothesis:** Blue side and red side are equally likely to win; the probability that blue side wins a game is 0.5, and any difference in the observed win rate is due to random chance.
- **Alternative hypothesis:** Blue side and red side are not equally likely to win; the probability that blue side wins is not 0.5.
- **Test statistic:** the absolute difference between the proportion of games blue side won and 0.5.
- **Significance level:** 0.05.

We used one row per game, because red side's result is always the opposite of blue's; counting both rows would double count each game. Under the null, each game is a fair coin flip, so we simulated 100,000 sets of 12,519 coin flips. We used a two-sided test because either side could plausibly be favored: blue side picks first in the draft, but red side gets the last pick.

<iframe src="assets/blue-side-test.html" width="800" height="600" frameborder="0"></iframe>

**Result:** Blue side won **52.5%** of 12,519 games. None of the 100,000 simulations came that far from 50%, so the **p-value is below 0.00001**. We reject the null hypothesis: the data suggest blue side wins more often than chance alone would explain. This doesn't prove that the side itself causes the difference. For example, if stronger teams more often earn side selection and choose blue, that alone could produce part of the gap.

---

## Framing a Prediction Problem

**We predict whether a team wins its game (`result`) using only information available 15 minutes into the game.** This is a **binary classification** problem. We chose `result` because it directly answers our question: if the 15-minute state of a game predicts the winner well, the early game largely decides the match.

**Time of prediction:** 15 minutes into the game. Our features are the gold, experience and creep score differences at 15, kills and deaths by 15, first blood (counted only if it happened by 15 minutes, which we know is true exactly when there was at least one kill by 15), side and league. We don't use first dragon: the data has no timestamp for it, so we can't be sure it was taken before 15 minutes. We never use end-of-game statistics such as total kills, barons, towers or game length.

**Metric: accuracy.** Every game has exactly one winner and one loser, so the classes are perfectly balanced, and wrongly predicting a win is no worse than wrongly predicting a loss. With balanced classes and equal error costs, accuracy is easy to interpret, and F1-score (designed for imbalanced classes or when one kind of error matters more) would add little.

**Train/test split:** The two rows of a game mirror each other: red's gold difference is the negative of blue's, and the results are opposite. If a game's blue row were in training and its red row in testing, the model could effectively see the test answer. So we split by game, putting 75% of games in the training set and 25% in the test set. We used the same split for both models.

---

## Baseline Model

Our baseline is a **logistic regression** with two features, implemented in a single sklearn Pipeline:

- `golddiffat15` (**quantitative**), left as-is.
- `side` (**nominal**), one-hot encoded with one category dropped, since the second column would be redundant.

There are no ordinal features.

**Performance:** **75.4% accuracy** on the unseen test set (73.8% on the training set, so it isn't overfitting). That is far better than the 50% we'd get by guessing, which shows that gold at 15 minutes carries a lot of information. But we don't think the baseline is as good as it could be: it only sees one dimension of the early game and ignores experience, kills and objectives, and it treats a gold lead the same way in every league.

---

## Final Model

**Features we added, and why they help:**

- **`xpdiffat15` and `csdiffat15`:** an experience lead means level advantages in fights, which gold alone doesn't capture. A creep score lead reflects lane control that turns into gold later in the game.
- **`killdiff15` (engineered: kills minus deaths by 15):** gold leads can come from safe farming or from winning fights. A kill lead also means opponents spent time dead and lost map pressure, so this describes *how* the lead was built.
- **`firstblood15` (engineered: first blood, but only if it happened by 15 minutes):** the raw `firstblood` column could come from after 15 minutes in very low-kill games, which would leak future information. First blood gives extra gold and early map pressure, so it shows which team won the first fight.
- **`league`** (one-hot encoded, with rare leagues grouped together): play styles differ by region; for example, LCK games are slower and lower-scoring, so a lead may be converted differently there.
- Numerical features are **standardized** so that logistic regression's regularization penalty treats them on the same scale.

**Model selection:** We used `GridSearchCV` with 5-fold cross-validation on the training set (folds split by game) to compare:

- A **random forest**, tuning `max_depth` (4, 8, 12) and `min_samples_leaf` (5, 20, 50), which control how complex each tree can be.
- A **logistic regression**, tuning `C` (0.01, 0.1, 1, 10), which controls regularization strength. This matters because gold, XP and CS differences are strongly correlated.

The best model was a **logistic regression with C = 0.01** (strong regularization, which fits how correlated the gold, XP and CS differences are), with 74.7% cross-validation accuracy. The random forests were slightly worse, which suggests that the relationship between early leads and winning is mostly additive, so a linear model captures it well.

**Performance:** The final model reaches **76.3% accuracy** on the same test set, compared to **75.4%** for the baseline: an improvement of 0.9 percentage points, or 48 more correct predictions out of 5,316 test rows. The remaining errors (about 1 in 4 predictions) mostly reflect comebacks: pro teams still regularly win from behind after 15 minutes, which no 15-minute snapshot can foresee. To answer our question, then, the early game matters a lot, but it doesn't decide everything.

---

## Fairness Analysis

Does our model perform worse for games outside the major leagues?

- **Group X:** games in the major leagues that report complete data: LCK (Korea), LEC (Europe) and LCS (North America). The LPL is a major league, but it's missing 15-minute data, so it isn't in the test set.
- **Group Y:** games in all other leagues.
- **Evaluation metric:** accuracy.
- **Null hypothesis:** Our model is fair. Its accuracy for major-league and other games is roughly the same, and any difference is due to random chance.
- **Alternative hypothesis:** Our model is unfair. Its accuracy for games outside the major leagues is lower than for major-league games.
- **Test statistic:** accuracy (major leagues) minus accuracy (other leagues).
- **Significance level:** 0.05.

We shuffled the group labels by game, since both rows of a game are in the same league, and ran 5,000 permutations using the predictions of our final model.

<iframe src="assets/fairness-test.html" width="800" height="600" frameborder="0"></iframe>

**Result:** The model's accuracy is 73.4% for major-league games and 76.6% for other games, a difference of -3.2 percentage points. The **p-value is 0.882**, well above 0.05, so we fail to reject the null hypothesis. We don't have evidence that the model performs worse for games outside the major leagues. Its accuracy is actually lower for major-league games, perhaps because top teams are better at coming back from early deficits, but with only 488 major-league test rows, that difference is consistent with random chance.
