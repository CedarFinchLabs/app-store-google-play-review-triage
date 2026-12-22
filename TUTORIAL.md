# How to sort App Store and Google Play reviews into a Python support queue

A one-star crash report and a two-star login complaint need different owners. An average rating hides both details. A useful support export should surface the most urgent reviews first and leave ambiguous cases for a person.

We’ll use three fictional app reviews and a short set of English keyword rules that you can inspect and change.

## Run the offline example

You'll need Python 3.9 or newer. [Download the example ZIP](https://github.com/CedarFinchLabs/app-store-google-play-review-triage/archive/refs/heads/main.zip), extract it and open a terminal in the folder containing [example.py](https://github.com/CedarFinchLabs/app-store-google-play-review-triage/blob/main/example.py).

```sh
python3 example.py
```

This reads the fictional data in `sample.json` and writes `report.csv`. No API key, account or package installation is needed. Each run replaces that CSV.

## Check the routes with an ambiguous example

The example keeps reviews with one or two stars and looks for stability, account and billing terms. Add one complaint with no matching keyword. It should reach manual review rather than silently disappear.

Save this as `check.py` next to `example.py` and run `python3 check.py`.

```python
from example import load, report

rows = load(False)
rows.append({"stars": 2, "text": "The last update is confusing"})
queue = report(rows)
for item in queue:
    print(item["stars"], item["route"])
assert len(queue) == 3
assert queue[-1]["route"] == "Manual review"
```

### Expected output

```text
1 Stability
2 Accounts
2 Manual review
```

## Audit the rules before assigning tickets

Try changing the extra complaint to “No more crashes, but I need a refund”. A simple substring matcher can send it to Stability because it sees “crash” first. A good first deployment is a suggested route column that support agents can correct.

When comparing releases, keep the store, country and time window visible. If only three people reviewed an update, one complaint changes the low-rating share by 33 percentage points. ReviewBatch requires 30 reviews per version for its main version comparison. That threshold still leaves uncertainty.

## Try a live ReviewBatch export

Use an iOS numeric ID and an Android package name in `apps`. Set `country` and `language`, then leave `analysis` off for the basic queue. Reusing the watchlist with `onlyNew` enabled skips unchanged reviews. The chart below comes from a separate UK analysis sample. Keep raw text private because customers sometimes include contact details.

![Low-rating percentages across four UK app listings with 500 reviews per listing](preview.png)

[Cedar Finch](https://github.com/CedarFinchLabs/app-store-google-play-review-triage) maintains [ReviewBatch on Apify](https://apify.com/obliging_marshland/review-batch). The offline exercises are free. The optional live request uses your own Apify credits. Check [current pricing](https://apify.com/obliging_marshland/review-batch/pricing) before running it.

Set `APIFY_TOKEN` in your environment using a secret manager, then run `python3 example.py --live`. Keep your token out of source files. The [n8n workflow](https://github.com/CedarFinchLabs/app-store-google-play-review-triage/blob/main/workflow.json) offers another route with its own inputs and credential. The offline checks above use the fixture even after a live export.

*Written with AI assistance. The offline Python examples were tested against the linked sample data.*
