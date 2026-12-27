# Natural language processing assignments

Five notebooks from my NLP course in 2024.

| Notebook | Task | Result |
|---|---|---|
| Assignment 1 | Spot spam in 5,572 text messages with a random forest | F1 of 0.893, or 0.905 after cleaning the text |
| Assignment 2 | Sentiment of film reviews, using three kinds of word2vec vectors | F1 of 0.877 (skip-gram), 0.859 (CBOW) and 0.852 (pre-trained) |
| Assignment 3 | Find dates in sentences with regular expressions | 99 of 99 correct |
| Assignment 4 | Sentiment of film reviews with RNN and LSTM networks | 100%, because of a bug |
| Assignment 5 | Fine-tune a small transformer on the same reviews | F1 of 0.919 |

## Two results to be careful with

- **Assignment 4 didn't learn anything.** The labels were converted to numbers twice, which turned every one of them into 0. The networks only had to answer "negative" every time. [This page](https://ronit-mehta.vercel.app/work/perfect/) lets you repeat the mistake.
- **Assignment 3 was written and scored on the same 99 examples**, so it says little about dates written in other ways.

## Data

- `spam.csv`: text messages for assignment 1
- `IMDB Dataset.csv/`: 50,000 film reviews for assignments 2, 4 and 5
- `date_parser_testcases.csv`: sentences with dates for assignment 3

The notebooks use file paths from the computers they were written on, so change those first. Assignment 4 also needs the GloVe 6B word vectors, which aren't included.
