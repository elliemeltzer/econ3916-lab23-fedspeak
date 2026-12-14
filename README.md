# Reading the Fed: FOMC Minutes as Data

## Objective
I used natural language processing to analyze changes in the Federal Reserve's language and sentiment over time.

## Methodology
- Cleaned and tokenized 243 FOMC meeting minutes from February 2000 to July 2026.
- Built a TF-IDF matrix with 243 documents and 5,000 terms.
- Calculated and visualized net sentiment and uncertainty using LM-style word lists.
- Implemented and validated a custom `tfidf_score()` function.
- Compared sentiment distributions before and after March 2020.

## Key Findings
- The highest average TF-IDF terms included messrs, july, and loan.
- Mean net sentiment was 0.0070, with the most negative meeting occurring on December 16, 2008.
- Sentiment declined during the financial crisis and COVID-19.
- TF-IDF identified emerging topics that fixed word lists missed, including coronavirus (0.01852) in March 2020.
- After March 2020, mean sentiment decreased from 0.008107 to 0.003127, while measured uncertainty slightly decreased from 0.021894 to 0.021087.
