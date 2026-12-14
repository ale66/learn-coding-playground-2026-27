# French protest Telegramsphere

Method replication of Anastasi et al. (2026): 2 seeds -> snowball sampling -> top 5 -> lexicon score over time.

## Run
1. Get `api_id` and `api_hash` from https://my.telegram.org
2. `pip install -r requirements.txt`
3. Open `eksamen.ipynb` and run the cells from the top
4. Type your `api_id` and `api_hash` when the first cell asks (they are not saved in the file)

## Settings
- Seed channels: `@attacfrance`, `@extinctionrebellionfrance`
- Start date: 1 September 2026
- Round 2: 10 most cited channels; final: top 5 by visits
- Lexicon: `lexicon.txt` (the same list is in the notebook, section 4)

The login (`*.session`) and the data (`*.csv`) are kept out of git.
