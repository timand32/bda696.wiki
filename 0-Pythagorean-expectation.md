# Pythagorean Expectation

[0] https://en.wikipedia.org/wiki/Pythagorean_expectation
Most this section uses the Wiki article as a reference.

[Pythagorean Expectation](https://en.wikipedia.org/wiki/Pythagorean_expectation) is a team baseball metric that tries to estimate how many games a team should win. My assumption was that if it's a decent way to estimate a team's performance over time, comparing a home team's Pythagorean expectation with the away team's would be a predictive feature in a model. The Wikipedia article a few common versions; I've aliased 3 of these as "pyth0", "pyth1", and "pyth2" in my project

## Equations

### pyth0

In it's simplest form, the equation just the amount of runs a team has scored squared divided by their runs squared plus their opponent's score (runs allowed). Computing this would involve knowing how many runs and runs allowed both teams have before the start of each game.

![Image of first Pythagorean expectation function](https://wikimedia.org/api/rest_v1/media/math/render/svg/e1d73404fdcf826af1a8d4f71bc8ae02b5a44136)

### pyth1

The Wikipedia article mentions that using an exponent of 1.83 instead of 2.00 tends to perform better. This would be pretty easy to compute from the original exponent of 2.00.

![Image of second Pythagorean expectation function](https://wikimedia.org/api/rest_v1/media/math/render/svg/eacc47d0c24ae1b8832b5c5bcbeb3813b3a7c6ab)

### pyth2

A third form of Pythagorean expectation uses a changing exponent based on G (games played) as well as R (runs) and RA (runs allowed). This would only be slightly harder to calculate than the first two.

![Image of third Pythagorean expectation function](https://wikimedia.org/api/rest_v1/media/math/render/svg/17c6fe80fb4d457c4d502d8a58d776e158ceb52b)

## Queries

These took an annoyingly long time for me to figure out.

### `team_performance`

I knew that I would need to figure out runs, runs allowed, and games played for each team, for each game in the data set. I collected these statistics from the `inning` table. Note:

1. The `game_id` in the inning table was a string type, I had to cast it into an INTEGER.
2. I reckoned that the MAX() value of R and RA among all the innings in a game would be the final result.
3. The data had home and away teams reported on the same line. Since I wanted a separate entry for each team, I filtered for home team and away team results separately and then unioned them together.
4. I took the chance to calculate a few other stats that seemed interesting at the time. These were things like if ties, overtime, or mercy rules seemed to have occurred, or if a games ending inexplicably early. I did not try modeling them, mainly because relatively few games fit into most of these categories. Overtime may be interesting for something at some point.


### `prior_game.sql` and `windows.sql`

Team scores for each game was only half of what I needed:

1. I needed to know what games occurred prior to each game.
2. Ideally, I needed to know this over *several* different periods, as it's not clear what rolling number of games is ideal for each statistic.

My original attempts with stored procedures and prepared statements didn't end up materializing. 

The solution I stubled into was creating a `prior_game` table which measure how many prior games a team had turing each game. I then ended up making a few different "windows" tables from this by making several tables that listed different amounts of previous games (10, 160, 320, and "career" - all prior games). I thought it would simplify things if I just had to calculate several different periods all at once. But this is not an advisable strategy, as things were hard to maintain and extend. If I did this over again, I would have taken time to set up dynamic queries either by taking more time to learn MySQL/MariaDB or by taking the time to automate it with Python or Bash scripts.


### `pythagorean_expectation.sql`

This is the file where the business of actually calculating this statistic was done. It mainly involved joining. I used two tables to look up rolling R and RA and another to calculate the estimates, but I really could have just used a subquery with one table. Each one looked similar to the equation below,

`(POWER(h_r, 2.00) / (POWER(h_r,2.00) + POWER(h_ra,2.00))) AS home_pyth0`,

just with different exponents or using a_r and a_ra (away team stats).

I also calculated the differences and rations between the home team and away team estimate, on a hunch that they'd be more useful than the estimates by themselves.

## Results

These results should be located in `./docker-output/reports/pythagorean/` after fully running the docker-compose app.

### Predictors

![Image of predictor scores](./images/pyth_predictors.png)

![Image of a difference from mean plot.](./images/pyth_bin.png)

The difference between pythagorean expectations from a period of 160 games seemed to be the most promising predictor: it's logistic regression scores are good, and there's a clear pattern in the mean response vs bin plot in populous bins. I think this makes intuitive sense: 160 games is roughly the length of a baseball season, so the rolling estimate is long enough to know if a team has had a good or bad season but not too long that it's no longer able to tell if they are improving or declining.

Interestingly, all three versions of the estimate seem to perform similarly, with the simples one being scored the best on-paper. I think this makes sense: the wiki article noted that the other esimates are really only useful in edge cases, which are probably being averaged in a 160 game period.

### Correlations

![Image of correlation scores](./images/pyth_corr.png)

Unsurprisingly, there are a lot of correlations. Most of these estimates are meant to capture the same information. There's slightly less correlation between the really short periods and really long periods, but still higher than we'd like to use. I was dissapointed, because I though combining long and short periods would have been interesting to combine.

There was very little correlation between home and away team estimates, however. I kept this in mind for later when I tried adding predictors to models.

### Combinations

![Image of combination scores](./images/pyth_bf.png)

Home, away seem to have the highest difference when combined. As they also have low correlation, it will probably be worth it to try modeling them together.

### Models

![Image of model scores](.images/../images/pyth_models.png)

Not a terrible start.

After trying 10 runs with 5 different un-tuned estimators, we managed to get averages accuracy about 1% above `home_team_wins`, and with some models not going below 50%.

Combining home and away in a model seemed to help certain estimators, but be pretty similar to a simple difference in others.

Some models seem eager to try predicting `home_team_wins`=0, but were unfortunately bad at it:

![Image of a confusion matrix](./images/pyth_nb_cf.png)

Others seem to get about have of each class right and wrong.

![Image of a confusion matrix](./images/pyth_log_cf.png)

Note that these confusion plots are saved in the /plots/ folder of /reports/pythagorean/.
