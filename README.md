# Assignment
## Data Preprocessing
1. Load the IMDb dataset (code provided above).
2. Tokenize each review at the word, character, and sentence levels. Choose the most appropriate approach for this task and justify your choice.
3. Apply lemmatization or stemming and normalize the text data (convert all text to lowercase). Justify your choice between lemmatization and stemming.
4. Remove stop words and unproductive tokens (for example, words that occur too frequently or, conversely, words that occur only a few times).
5. Perform a word frequency analysis of the reviews.
6. Analyze text length. You may remove excessively long or short texts, or analyze them at your discretion.
## Duplicate Data Analysis
1. Check whether the dataset contains duplicate reviews. Remove exact duplicates.
2. Use fuzzy matching to identify and remove similar reviews, if any, that may be worded differently but have the same meaning. Justify your choice of fuzzy matching threshold.
## Text Group Analysis
1. Use n-gram analysis to examine the dataset prepared in the previous steps. Identify reviews that overlap in terms of n-gram frequency.
2. Analyze reviews based on the frequency of specific words (for example, if two reviews contain a similar number of occurrences of the word "good," consider them similar).
3. In your opinion, is it possible to identify groups of positive and negative reviews based on the previous two steps? Explain your reasoning.
4. Which words occur most frequently in positive and negative reviews?
5. Is there a difference in the lengths of positive and negative reviews?
