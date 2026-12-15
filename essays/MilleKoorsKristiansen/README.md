# Extracting and Analysing Messages from Telegram Channels

An exam project that downloads messages from public Telegram channels with Python and [Telethon](https://docs.telethon.dev)

> **Course:** _Coding for Computational Social Science_  
> **Author:** MilleKoorsKristiansen  
> **Date:** 14/12/2026

---

## Aims

1. Collect messages from one or more **public** Telegram channels.
2. Turn them into a clean dataset (CSV or JSON).
3. Answer at least one research question with the data.
4. Document the method so that someone else can repeat it.

## Research question
How does the frequency of protest related messages vary across selected English-speaking Telegram channels between October 16 and October 25, 2026?

# Instructions
To run my code plaese run pip install -r requirements.txt in the terminal

## Results and methodological limitations 

## Snowball sampling and channel selection 

My seed channel is WeTheMedia, and my other researched channels are sgtnewsnetwork, police_frequency, libsontiktok and insiderpaper. The initial exploration of Telegram channels was conducted in collaboration with other students. We investigated which channels our respective seed channels referred to through forwarded messages, Telegram links and mentions. This process allowed us to identify potential connections between channels and explore the broader Telegramsphere. 
Based on this collaborative exploration, four additional channels were selected for further analysis alongside my seed channel. The purpose of this sampling process was to establish a dataset of interconnected channels rather than selecting channels entirely at random.

# Preliminary keyword filtering 

To identify potentially protest related messages within the collected dataset, I initially conduced a keyword-based filtering process. The preliminary search included general protest-related terms such as protest, protesters, protestors, demonstrations, riots and rioters, including singular and plural variations.

Regular expressions were used to identify these terms as whole words while ignoring differences between uppercase and lowercase letters. The purpose of this initial filtering was to narrow down the dataset and establish an empirical foundation for the construction of a more comprehensive lexicon.

# Lexicon construction

Following the initial filtering, I manually examined up to ten of the most-viewed matching messages from each Telegram channel. Selecting messages from each channel individually ensured that the construction of the lexicon was not exclusively influenced by the channels with the highest number of views.

Through this manual inspection, I identified additional terms associated with protests, participants, public unrest and responses to protests. This resulted in a lexicon consisting of 19 keywords.

The lexicon combines a deductive and an inductive approach. While the preliminary keywords were selected based on an existing understanding of protests, the extended lexicon was informed by the empirical material collected from Telegram.

The final lexicon was subsequently applied to the entire collected dataset to identify potentially protest-related messages, including messages that were not captured by the preliminary filtering.

# Lonitudial analysis

After applying the final lexicon to the collected dataset, the matching messages were grouped by date and Telegram channel. This made it possible to investigate the temporal distribution of protest-related communication between October 16 and October 25, 2026.

Two line charts were created using Matplotlib. The first chart illustrates the overall number of protest-related messages per day across the selected channels, while the second chart distinguishes between the individual channels.

The purpose of these visualisations is to identify temporal patterns, peaks in communication and differences between the selected Telegram channels.

# Methodological limitations

Several methodological limitations should be considered when interpreting the results.

First, the lexicon-based approach may generate false positives, as certain keywords do not necessarily refer to protests in every context. For example, the word "arrested" may appear in messages concerning unrelated criminal activities, while "rally" may refer to a political campaign event rather than a protest.

Conversely, the approach may generate false negatives, as messages concerning protests may not contain any of the selected keywords. Furthermore, protest-related content communicated exclusively through images or videos may not be captured by the text-based analysis.

Another limitation concerns the sampling process. Since the channels were identified through references from selected seed channels and collaborative exploration, the dataset does not necessarily represent the broader English-speaking Telegramsphere.

The message limit applied during data collection may also affect the temporal coverage of the dataset. Highly active channels may reach the collection limit before the entire study period has been covered. Consequently, differences between channels may partly reflect differences in posting activity and data availability.

One more limitation was the difficulty of identifying suitable Telegram channels during the snowball sampling process. Many of the channels identified through our initial seed channels did not refer to other channels, leading to dead ends in the sampling process. Additionally, some channels primarily shared videos with little or no accompanying text, making them unsuitable for a lexicon-based analysis. Consequently, a considerable amount of time was spent identifying a suitable seed channel that provided both relevant textual content and connections to other channels. This may have introduced a selection bias towards channels with more textual content and stronger connections within the Telegramsphere.

Finally, the current visualisations measure the number of messages containing at least one keyword rather than the total number of individual keyword occurrences. A message containing several keywords is therefore counted only once. The results should consequently be interpreted as the frequency of potentially protest-related messages rather than the overall frequency of protest-related terminology.
