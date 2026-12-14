Clustering Economies with K-Means
Objective

I grouped the world's economies by ten development indicators with K-Means. Then I checked how those groups compare with the World Bank's income classification.

Methodology
Loaded a saved copy of 10 World Bank World Development Indicators (downloaded 4 October 2026): GDP per capita (PPP), life expectancy, infant mortality, primary enrollment, the Gini index, CO2 per person, internet use, trade, unemployment and urbanization.
Dropped the 47 World Bank aggregates (regions and income groups) and every economy missing more than four indicators, which left 209 countries.
Filled the remaining blanks with each column's median, and recorded which cells were filled. 18.2% of the Gini values had to be filled.
Standardized all ten indicators with StandardScaler, so that GDP's large scale would not decide the distances on its own.
Fitted K-Means with K=4 (k-means++ starts, one start, seed 42).
Compared K from 2 to 10 with the elbow (WCSS) and the mean silhouette score.
Drew the clusters on the first two principal components.
Cross-tabulated the clusters against the World Bank's four income groups.
Wrote my own prompt asking an AI for a choose_k function that picks K by silhouette, and checked its output line by line against my own numbers.
Take-home: applied the same pipeline to the 20,640 California Housing block groups, with the target, median house value, left out.
Key Findings
K=4 gave clusters of 53, 11, 51 and 94 countries. The 11-country cluster stands out for high unemployment and inequality, and is mostly Southern African economies.
The silhouette was highest at K=2 (0.2729), against 0.2065 at K=4. Even the best score is far below 1, so the countries look more like one development gradient than separate groups. K=4's lead over K=3 depended on the one random start.
The two principal components keep 54.8% of the variance.
The clusters partly match the income groups. 50 of the 51 countries in the richest cluster are High income, and 24 of the 25 Low-income countries are in one cluster. But the 94-country middle cluster mixes 27 High-income, 50 Upper-Middle, 16 Lower-Middle and 1 Low-income economy. 15 of those 27 High-income economies had at least one value filled with the median, which pulls them toward the middle.
The AI's function matched my results in one round: all 17 silhouettes and both chosen K values (2 for K=2–10, 4 for K=3–10) were exactly the same. When I changed it to keep the best of ten starts, the chosen K for 3–10 became 5. The answer depends on that setting.
California Housing: the silhouette favoured K=2 (0.3328), but that split is mostly north against south. I chose K=3 (0.3164). It adds a high-income cluster of 2,955 newer block groups with large homes, alongside older, lower-income Southern California and middle-income Northern California. Location and income drive the split.
