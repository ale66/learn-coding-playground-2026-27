# Protest words on French Telegram channels (summer 2023)

**Course:** Coding for Computational Social Science
**Author:** Isha Pawar
**Date:** 15/12/2026

This is a method replication of Anastasi, Pilati & Lavorgna (2026). The paper studies Italian anti-vaccine channels on Telegram. I use a simpler version of its method on the riots in France.

## Research question

How did the use of protest words change across connected Telegram channels from 27 June to 30 September 2023?

My guess was that the words peak just after Nahel was killed (27 June) and then go down.

## Method

1. **Seeds:** `@franceriotinfoenglish` (English) and `@relaisinformation` (French). Both are public and posted about the riots.
2. **Snowball sampling:** I find cited channels through forwards, `t.me/` links and `@mentions`, in two rounds, and keep up to 5.
3. **Lexicon:** 31 English and French words. "police" came from the frequent words, and I added the others from what I know about the events.
4. **Relevance score:** the number of lexicon words, added up per channel and day.
5. **Plots:** daily score per channel, and the top 5 words per week.

## Results

- Only one derived channel could be used, `@emeutesfrance`. `lenouveaumedia` does not exist and `clementlanot` had no messages in the period.
- The final data has 931 messages from three channels, and 827 of them have text.
- The most used words are "police" (78), "nahel" (45), "émeutes" (42), "nanterre" (22) and "gendarmes" (15).
- The words are used most from 29 June to early July, then drop quickly.

## Limitations

- The channels cover different dates: `franceriotinfoenglish` 1 to 3 July, `emeutesfrance` 29 June to 23 July, and `relaisinformation` 13 July to 28 September. Part of the drop comes from this.
- Three channels are a very small sample.
- I compare raw counts, so channels that post more can score higher.
- A word like "police" can appear in news that is not about the riots.

## How to run

1. Install the libraries: `pip install -r requirements.txt`
2. Get your keys at [my.telegram.org](https://my.telegram.org).
3. Create a file called `.env` in the same folder:
   ```
   API_ID=your_id
   API_HASH=your_hash
   ```
4. Open the notebook and run all cells from top to bottom. The first time, Telegram asks for your phone number and a login code.
