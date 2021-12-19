# Defense-independent pitching statistics (DIPS)

[2] https://en.wikipedia.org/wiki/Defense_independent_pitching_statistics
Again, most of this section uses the Wiki article as a reference.

[Defense-independent pitching statistics](https://en.wikipedia.org/wiki/Pythagorean_expectation) are metrics that try to measure pitchers in isolation. My assumption was that if pitchers are the most valuable individual players on a team, using a state that isolates them would be predictive.

## Equation

I focused on Defense-Independent Component ERA (DICE), shown below:

![Image of BsR base function](https://wikimedia.org/api/rest_v1/media/math/render/svg/d97535371fd03d9cedaa2039c814947a00a529a1)


## Query

### `dips.sql`

Similar to the past queries, I joined statistics on the rolling window table. These statistics came from the `pitcher_count` table in the original database.

## Results

These results should be located in `./docker-output/reports/dips/` after fully running the docker-compose app.

### Predictors

![Image of predictor scores](./images/dips_predictors.png)

![Image of two violin plots](./images/dips_ip.png)

So there definitely is an issue with the way I have counted innings, as it performed way too good on a linear regression. These two plots are the inverse of each other, but from what I can tell on my query, I'm gathering the right count for each starter.

Paradoxically, this didn't even seem to do that well in a model.

Meanwhile, the DICE difference between home and away teams seems to be as promising as it looks.

![Image of a difference from mean plot.](./images/dips_dice.png)

![Image of a difference from mean plot.](./images/dips_bin.png)

These plots show that very high DICE differences are pretty predictive of teams losing, and very low DICE differences are **very** predictive of teams winning. However, the majority of pitchers have similar DICE statistics. As we'll see later, this keeps it being as strong of a predictor as it appears.

With more time to work on a final model, this could be a good way to reliably predict matches where one starting pitcher is much more skilled than the other starter.

### Correlations

![Image of correlation scores](./images/dips_corr.png)

I did measure DICE along side its component statistics. Though there is some correlation between DICE and its components, it's not as much as I anticipated. Again, home DICE and away DICE aren't too correlated, so we'll try combining them.

### Models

![Image of model scores](./images/dips_models.png)

Good, but not great. The best iterations have slightly higher means than the best from [pythagorean expectation](./0-Pythagorean-expectation.md). Combining home and away DICE didn't appear too helpful.
