# Triage App Store and Google Play reviews

Turn one and two star reviews into a support queue. Route likely crashes, account issues and billing complaints before a human reads the full review.

[Open ReviewBatch on Apify](https://apify.com/obliging_marshland/review-batch) · [n8n workflow](workflow.json) · [Example input](input.json)

**[Tutorial · How to sort App Store and Google Play reviews into a Python support queue](TUTORIAL.md)**

## Try it offline

Download and extract this repository. Open a terminal in its folder and run the following command with Python 3.9 or newer. No packages, credentials or network connection are required.

```sh
python3 example.py
```

Open `report.csv` in your spreadsheet app. Each run replaces this file. The bundled sample is fictional and its links are placeholders.

| stars | route | app | version | excerpt |
| --- | --- | --- | --- | --- |
| 1 | Stability | play:org.example | 2.1 | Crash on startup |
| 2 | Accounts | play:org.example | 2.1 | Cannot log in |

## Run with your data

1. Edit **apps, country, language, maxReviews** in `input.json`. Use iOS numeric IDs and Android package names. Keep the same watchlist for new and edited reviews. English keywords can misclassify feedback. Protect customer text.
2. Check [current pricing](https://apify.com/obliging_marshland/review-batch/pricing). Cedar Finch operates ReviewBatch. Live requests use your own Apify credits. Only send data you have permission to process.
3. Set `APIFY_TOKEN` through your local environment or secret manager. Keep it out of files and command history. Run once with the following command.

```sh
python3 example.py --live
```

If the request times out, check your Apify runs before retrying. An empty result produces a CSV with column headers only.

## Use n8n instead

Import [workflow.json](workflow.json) from file. Edit **Select apps and region** in n8n separately from the Python input. In the HTTP Request node select a Header Auth credential with name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`. Replace the placeholder inside the credential only.

Run manually and download the CSV from the final node. No schedule is enabled. No community nodes are required. Keep live outputs private.

MIT licensed integration examples · Cedar Finch
