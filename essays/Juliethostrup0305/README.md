# Extracting and Analysing Messages from Telegram Channels

An exam project that downloads messages from public Telegram channels with Python and [Telethon](https://docs.telethon.dev)

This project is inspired by the methodological framework of Anastasi et al. (2026).

> **Course:** _Coding for Computational Social Science_  
> **Author:** _Juliethostrup0305_  
> **Date:** _15/12/2026_

---

## Aims

1. Collect messages from one or more **public** Telegram channels.
2. Turn them into a clean dataset (CSV or JSON).
3. Answer at least one research question with the data.
4. Document the method so that someone else can repeat it.

## Research question

_How did the frequency of protest-related keywords evolve across connected Telegram channels between 16 and 23 October 2026?"_

## Seed channels

I explored different potential seed channels:

- @VELINFORMERET - Danish news channel (1,816 subscribers).
- @rybar_in_english - Russian news content in English (77,100 subscribers).
- @ciaoitalianews - Italian news content in English (1,235 subscribers).
- @WeTheMedia - US news channel (137,776 subscribers).

I found that many of the channels referred to Russian-language channels. I selected WeTheMedia because of its large audience and mentions to other English-language channels. I found the channel through Telegram's similar channels function.

## Method (what I did and why)

1. **Seed:** WeTheMedia was selected as the initial seed channel.

2. **Snowball sampling:** I identified other channels through Telegram links and @mentions. I selected four derived channels and repeated the process, but did not find additional channels that met my criteria in the second round of snowball sample.

3. **Date window:** I collected messages from 16 to 23 October 2026. I prioritised having the same time period rather than the same number of messages. The final dataset contains 1,936 messages from five channels.

4. **Lexicon:** I identified 11 protest-related keywords through manual inspection of the collected messages.

5. **Relevance score:** I counted keyword occurrences for each channel and day.

6. **Longitudinal analysis:** I used `Matplotlib` to visualise keyword occurrences over time, both across all channels and for each channel individually.

## Results

The highest number of keyword occurrences was observed on 17 October. The frequency decreased after 20 October. Sgtnewsnetwork had the highest number of keyword occurrences and contributed most to the overall trend.

## Limitations

- I could not find relevant English-language channels directly organising protests. Instead, I focused on channels reporting on protests.
- The channels have different numbers of messages, which affects the comparison.
- My second round of snowball sample did not show anything relevant.
- The keywords may appear in contexts unrelated to protests or Europe.
- The snowball sampling process was partly manual. Automating the process would make the data collection more efficient.
- Only public and accessible channels were included.

## How to run

1. Install the required packages: `pip install -r requirements.txt`
2. Add your own Telegram API credentials for data collection.
3. Open the Jupyter Notebook and run the relevant cells.
