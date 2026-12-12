# World Cup Goals: Men's vs Women's Matches

An exploratory hypothesis test on whether women's international soccer matches have more goals than men's.

## Data
FIFA World Cup matches from 2002 onward: 384 men's matches and 200 women's matches.

## Question
Is the average number of goals in women's World Cup matches higher than in men's?

- Null hypothesis: the mean goals are the same.
- Alternative hypothesis: women's matches have a higher mean.
- Significance level: 0.10

## Approach
1. Filtered both datasets to World Cup matches since 2002.
2. Calculated total goals per match.
3. Checked the goal distributions for normality.
4. Ran a one-sided test and compared the p-value to alpha.

## Results
- Women's matches: 2.98 goals on average
- Men's matches: 2.51 goals on average
- p-value: about 0.005

The p-value is below 0.10, so the null hypothesis is rejected. Women's World Cup matches have more goals on average.

## Tools
Python, pandas, SciPy, pingouin, Matplotlib
