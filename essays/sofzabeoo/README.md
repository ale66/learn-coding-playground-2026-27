# Extracting and Analysing Messages from Telegram Channels

An exam project that downloads messages from public Telegram channels with Python and [Telethon](https://docs.telethon.dev)

> **Course:** _Coding for Computational Social Science_  
> **Author:** _sofzabeoo_  
> **Date:** _15/12/2026_

---

## Aims

1. Collect messages from one or more **public** Telegram channels.
2. Turn them into a clean dataset (CSV or JSON).
3. Answer at least one research question with the data.
4. Document the method so that someone else can repeat it.

## Research question

_The Italian pro-Palestinian Telegramsphere in autumn 2026: how did protest-related keywords evolve over time?_

## Settings

Seed: `giovanipalestinesi`, date: 12/12/2026, 200 messages per channel, 2 snowball rounds, top 5 channels by number of mentions.

## Project structure

- `palestinesi-analysis.ipynb`: main notebook
- `data/`: downloaded messages
- `baseline-notebook-sofus-old.ipynb`: first draft

## Limitations:

With only 200 messages per channel the channels cover different periods. The top 5 is inflated by sister channels linking to each other (chronocol 572 mentions, only 4 citing channels), and the scores are counts. Also, the lexicon is only in italian, so channels posting in other languages ie. english, would score close to 0 even if they discuss protest
