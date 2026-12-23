# Spam Message Detector

Classifies SMS messages as spam or ham using TF-IDF, Multinomial Naive Bayes
and Logistic Regression.

## Dataset
SMS Spam Collection, UCI Machine Learning Repository (Almeida and Hidalgo).
https://archive.ics.uci.edu/dataset/228/sms+spam+collection
5,574 messages: 4,827 ham and 747 spam.

## Metrics (spam class, 20% test set)
PASTE YOUR TABLE HERE

Best model by F1: Logistic Regression

## Why not accuracy?
About 87% of messages are ham, so labelling everything as ham would score
about 87% accuracy while catching no spam.

## Error examples (spam predicted as ham)
| Message (shortened) | Probability | Likely reason |
|---|---|---|
| "Ever thought about living a good life..." | 0.36 | Friendly, everyday words |
| "Your weekly Cool-Mob tones are ready..." | 0.30 | Rare song and artist names |
| "Hi ya babe x u 4goten bout me?..." | 0.06 | Chatty style; label is debatable |
| "Hi if ur lookin 4 saucy daytime fun..." | 0.28 | Slang and joined-up words |
| "You have 1 new voicemail..." | 0.49 | Very short, ordinary words |

## Possible improvement
Lower the 0.5 threshold or use class_weight="balanced" to catch more spam,
at the risk of more false alarms.

## How to run
Open spam_detector.ipynb in Google Colab and run all cells.
