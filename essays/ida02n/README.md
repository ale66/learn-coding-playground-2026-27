# Extracting and Analysing Messages from Telegram Channels

An exam project that downloads messages from public Telegram channels with Python and [Telethon](https://docs.telethon.dev)

> **Course:** _Coding for Computational Social Science_  
> **Author:** _ida02n_  
> **Date:** _12/2026_

---

## Aims

1. Collect messages from one or more **public** Telegram channels.
2. Turn them into a clean dataset (CSV or JSON).
3. Answer at least one research question with the data.
4. Document the method so that someone else can repeat it.

## Research question

_The October 2026 riots in Milan and elsewhere: how did posting activity evolve over time?"_

My research question:
"How is the theme of 'protest' present online in global news channels on Telegram, and how do they evolve from the 15th October to 18th October"

1. Datacollection/Sampling:
I choose the dates in my research question to see what happend before the 17th October where the big riot in Italy took place. I choose to look at the dates 15th and 18th October to see what happend before and after in terms on protests and riots.
Starting from the first seed "Ciaoitalianews" without luck to find a relevant new seed from snowball sambling, I gave it another try to manualy find an English news channel to continue the search with brics_info that did not have any forwards either. 
Lastly I had luck with the Seed WeTheMedia with 11 forward channels. Here I researched with the first snowball sample round and found the one with most forwards SGTnewsNetwork, and the other channels that gave relevant content to collect in total 5 channels. 
Overall: What I did here to find the main seed channel was with manual search and ended with snowball sampling to be find forward messageing in the channels to lead me to similar channels.

2. Datastructure:
I chose to sample N = 100 on the seedchannel and each forwarded channel. 
I for each made sure to use the .json file, to work on the data locally on the computer. I did this to ensure the data was consistent and would not change from new updates on the channel to analyze the same set of data each time. This also divided the datacollection from the analysis. 
I chose a relatively simple datastructure with 4 diffrent keywords from manual search for relevance on the theme of 'protests'.
I first did a count on each keyword from my lexicon, to see how many times the keywords were mentioned in totalt across the channels.
Secondly I did a count on each keyword mentioning on across the channels on the diffrent dates, the 15h, 16th, 17th and 18th.
And at last a total count on how many times each keyword was metioned in total, which I saved in a new variable to use when visualizing my data.

3. Data visualization (using matplotlib.pyplot):
The first data visualization I made was a simple barchart to viasualize the total count of the 4 keywords. 
The second data visualization I made was a linechart to visualize the daily mention of keywords for each the 15th, 16th, 17th and 18th.

4. Findings from analysis:
The most used keyword: Riot
The day were most keywords where used: on the 18th, with significant growth building up.

5. Conclusion:
In conclusion I found most expententional growth from the keywords was on the ***17th October*** when the riot in Italy took place. I recognize this, as this was a growth from the event that took place in the October 2026 riots in Milan and elsewhere in Italy and also France.

6. Repeatiotion of research:
For further repeatition of the methode and code, I suggest looking into dates after the 17th October in either the Channels provided or prefably in channels with Italian or France origin. This is suitable for the people speaking the language, and I was not successfull looking into theese channel as I do not understand the language proberly to do the exact research on keywords.

7. Limitations:
A clear limitiation as mentioned before, was the language barrier to find relevant channels outside english speaking countries. Therefore it was not possible to find Italian groups to join, and the reason I chose to work with news channels instead.
It could also be interesting with a bigger sample on more data, and working with more keywords to get a more detailed insight on the topic. It could be beneficial to have more samples and more dates to get more data to make it a more complicated research design.
***And other channels has data from way back to the ex. the 10th

**more notatations for each step and specific code are to be found in the baseline-notebook-ida02n.ipynb