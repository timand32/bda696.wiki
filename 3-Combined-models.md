# Combined Models (DIPS)

My assumption for these combined models are that if Pythagorean expectation, BsE, and DIPS were not correlated, they might be complementary in a model (since they measure general team performance, batting performance, and pitching performance respectively).

## Strategy

I tried throwing the following combinations at the wall:

1. ["simple_ratio_roll160","dice_diff_sp_roll160","pyth1_diff_roll160",]

This

2. ["simple_ratio_roll160","home_dice_sp_roll160","away_dice_sp_roll160","pyth1_diff_roll160",]

3. ["simple_ratio_roll160", "home_dice_sp_roll160", "away_dice_sp_roll160", "home_pyth2_roll160", "away_pyth2_roll320",]

4. ["home_dice_sp_roll160","away_dice_sp_roll160","pyth1_diff_roll160",]

5. ["home_dice_sp_roll160","away_dice_sp_roll160","home_pyth2_roll160","away_pyth2_roll320",]

## Results

These results should be located in `./docker-output/reports/dips/` after fully running the docker-compose app.

### Predictors

![Image of predictor scores](./images/all_predictors.png)

Nothing surprising. DICE seems to dominate as an individual predictor, BsE is pretty far behind everything else when considered by itself.

### Correlations

![Image of correlation scores](./images/all_corr.png)

There didn't seem to be much correlation accross our predictor groups (Pythagorean expectation, BsE, and DICE).

### Models

![Image of model scores](./images/all_models.png)

Mean accuracy scores are much lower and variance is much higher all accross the board than models built from uncombined features. Discouraging results, but admittedly there's a lot more I could try. There are a lot more transforms and estimators I could have tried, as well as parameters I can grid search over and optimize.
