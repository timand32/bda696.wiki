# Base Runs (BsR)

[1] https://en.wikipedia.org/wiki/Base_runs
Again, most of this section uses the Wiki article as a reference.

[Base Runs](https://en.wikipedia.org/wiki/Pythagorean_expectation) is an underwhelmingly named metric that tries to estimate how many runs a team should score based on their current statistic. My assumption was that if it's at all accurate at estimating scores based on performance, one could predict a winner from the team with a higher estimated score. The Wikipedia article a few common versions; I've aliased 2 of these as "simple" and "offshoot" in my project.

## Equations

Different BsR equations are variations on the following function:

![Image of BsR base function](https://wikimedia.org/api/rest_v1/media/math/render/svg/e0f43a778209d82298d8810f2be92a3abcdaf2ac)


### simple

```
A = H + BB - HR

B = (1.4 * TB - .6 * H - 3 * HR + .1 * BB) * 1.02

C = AB - H

D = HR 
```

### offshoot

```
A = H + BB - HR

B = (1.4 * TB - .6 * H - 3 * HR + .1 * BB) * 1.02

C = AB - H

D = HR 
```

## Query

## Results

These results should be located in `./docker-output/reports/bsr/` after fully running the docker-compose app.

### `base_runs.sql`

I calculated this similar to [pythagorean expectation](./0-Pythagorean-expectation.md). I joined stats to a "window" table from a set of team statstics - this time, it was the table `team_batting_counts` from the original database. Most of the stats I needed were on it, but I had to calculate CS (batter caught stealing), SB (stolen bases), and TB (total bases) by adding some counts together. I also ran into a data inconsistency problem with this table: there are no SB nor TB counts recorded. This is possibly the reason for my second stat being off, as I'll mention later.
### Predictors

![Image of predictor scores](./images/bsr_predictors.png)

![Image of a difference from mean plot.](./images/bsr_bin.png)

The offshoot equation with more statistics did a bit worse than the simple version. I noticed that most of those numbers were close to zero, which is probably not what we'd expect run counts to be for all teams. The simple function is often around 4 or 5, which seems more reasonable for as an estimate of a team's score.

We can notice here that the predictors are much less promising by themselves than the pythagorian expectation predictors, however. The "best" mean response vs bin plot looks pretty flat. It also seems to be backwards (we would expect higher home/away ratios to have higher mean win percentages). I double checked my query, and I believe I have the home and away stats in the correct positions.

### Correlations

![Image of correlation scores](./images/bsr_corr.png)

Like [pythagorean expectation](./0-Pythagorean-expectation.md), there's a lot of correlation.

### Models

![Image of model scores](./images/bsr_models.png)

Noticably worse from our initial results with [pythagorean expectation](./0-Pythagorean-expectation.md). The best models do perform better (almost up to 60%) but the low ends definitely score worse, with all models having runs below 50% and means below our baseline of `home_team_wins`.

