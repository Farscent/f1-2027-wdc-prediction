Can machine learning predict the 2027 Formula 1 World Champion?

As an F1 fan interested in data science, I wanted to find out how much historical race results could tell me about the next championship.

I collected nine seasons of data from the Jolpica F1 API — 3,964 driver-race records across 196 Grands Prix — and investigated the relationships between grid position, finishing position, teammate performance and consistency.

A few findings stood out.

• Pole starters won 53.6% of races, and earned about 7.25 times as many GP points per race as P10 starters.

• Driver points and other team drivers’ points had a Pearson correlation of 0.622, illustrating how closely individual performance and shared team competitiveness are associated.

• Consistency takes context. A small variation in finishing position can describe a driver who regularly wins or a driver who consistently finishes near the back.

I then transformed race results into previous-season features and compared linear regression, Ridge regression and XGBoost against a previous-points baseline using expanding chronological validation.

I selected the reduced-feature Ridge model, which achieved a mean Spearman rank correlation of 0.813 across the 2023–2025 validation seasons.

The 2026 holdout was a particularly interesting reality check. The model predicted Lando Norris as champion, while Kimi Antonelli won according to my historical dataset. A major change in regulations can change the competitive order in ways previous-season data cannot anticipate.

For 2027, the model forecasts Kimi Antonelli as champion with approximately 377 points, followed by George Russell and Max Verstappen.

There is substantial uncertainty around that forecast, especially with car development, reliability and sprint scoring. I would like to explore more explicit regulation-era features and probabilistic season simulations in a future iteration.

Notebook, methodology and full forecast:
https://github.com/Farscent/f1-2027-wdc-prediction

Who do you think will win the 2027 World Drivers’ Championship, and what information would you add to the model?

#DataScience #MachineLearning #Formula1 #SportsAnalytics

