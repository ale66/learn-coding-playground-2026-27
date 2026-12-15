# Extracting and Analysing Messages from Telegram Channels

An exam project that downloads messages from public Telegram channels with Python and [Telethon](https://docs.telethon.dev)

> **Course:** _Coding for Computational Social Science_  
> **Author:** _ale66_  
> **Date:** _12/2026_

---

## Aims

1. Collect messages from one or more **public** Telegram channels.
2. Turn them into a clean dataset (CSV or JSON).
3. Answer at least one research question with the data.
4. Document the method so that someone else can repeat it.

## Research question

_How did protest-related posting activity evolve over time across the five selected English-language Telegram channels between October 16 and October 25, 2026, and how did individual channels differ in their activity?"_


## Seeds and channels
I explored different channels:

* @VELINFORMERET
* @france_student_riots_archive
* @FRANCE 24 English
* @WeTheMedia
* @giovanipalestinesi

I choose @wethemedia because of the language english and then also because it had a larger audience.

## Method 
* seed: @WeTheMedia
* Snowball sampling
* Date window: 16 october - 26 october
* Lexicon: 15 keywords
* Longitudinal analysis: mat.plot used

## Methodological reflections - limitations

* Weak snowball sampling 2 round
* weak data - does not show the related riot/protest the data illustrates
* the channels have different messages over time therefore a weak comparison
* Superficual keywords

## Answer to the RQ
Between October 16 and October 25, 2026, protest-related posting activity across the five channels rose sharply from 14 messages on October 16 to a peak of 36–37 messages on October 18–19, remained fairly steady at around 29–32 messages per day from October 20 to October 24, and then dropped to 21 messages on October 25.

Activity was largely driven by two channels—SGTnewsNetwork and police_frequency—while WeTheMedia, insiderpaper105, and libsontiktok stayed low throughout the period (0–4 messages per day). The two main channels also shifted in prominence over time: SGTnewsNetwork led during the initial surge from October 17 to October 20 (peaking at 22 messages on October 18), police_frequency peaked on October 21–22 (reaching 18 messages on October 21), and SGTnewsNetwork rose again from October 23 to October 25.


