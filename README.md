# Google Ads Transparency Scraper - Ads by Advertiser or Domain

Get the ads any advertiser runs on Google (Search, Display, YouTube, Shopping) from the Ads Transparency Center: ad ID, format, first and last shown, days shown, preview and image links. Search by advertiser name, domain or AR ID, in any country. No login.

**[Run it on Apify](https://apify.com/pomlabs/google-ads-transparency-scraper?utm_source=github&utm_medium=readme&utm_campaign=google-ads-transparency-scraper)**: no install, free credit on a new Apify account.

See **every ad an advertiser runs on Google** (Search, Display, YouTube, Shopping) from the public [Google Ads Transparency Center](https://adstransparency.google.com), as clean JSON. Type a **domain**, an **advertiser name** or an **advertiser ID**, pick a country, and get each ad with its format, the first and last day it was shown, how many days it ran, and links to the ad page, the preview and the image.

**No login, no cookies, no Google Ads account. You pay only for ads delivered.** Names that match no advertiser and searches with no ads are listed with the reason and never charged.

## What you get

For each ad:
- Advertiser name and advertiser ID (`AR...`)
- Ad ID (`CR...`) and the link to the ad page on the Transparency Center
- Format: `text`, `image` or `video`
- First shown and last shown (UTC), and the number of days the ad was shown
- Image URL (for text and some image ads) and the preview URL Google uses to render the ad
- The domain, when you searched by domain
- The estimated total number of ads for your search (`totalAdsRange`, the range Google shows)

## Use cases

- **Competitor research:** see which ads your competitors run, since when, and which ones they keep running for months (the winners).
- **Creative inspiration:** collect hundreds of text, image and video ads of a brand or a whole market.
- **Agency prospecting:** find who advertises on Google in a country, and how much.
- **Brand monitoring:** check who runs ads that point to your domain.

## Input

| Field | Type | Description |
|---|---|---|
| `advertisers` | array of strings | Domains (`nike.com`), advertiser names (`Magazine Luiza`), advertiser IDs (`AR17616181786180583425`) or Transparency Center links |
| `region` | string | 2-letter country code (`BR`, `US`, `DE`, `GB`...) or `anywhere`. Default `BR` |
| `maxAdsPerAdvertiser` | integer | Maximum ads for each line (0 = all). Default `40` |
| `format` | string | `all`, `text`, `image` or `video`. Default `all` |

```json
{
  "advertisers": ["mercadolivre.com.br", "Magazine Luiza", "AR15589870916631265281"],
  "region": "BR",
  "maxAdsPerAdvertiser": 200,
  "format": "all"
}
```

## Output

```json
{
  "advertiserName": "MAGAZINE LUIZA S/A",
  "advertiserId": "AR14248386603834671105",
  "adId": "CR08016618211023781889",
  "format": "video",
  "firstShown": "2026-11-19T15:25:30Z",
  "lastShown": "2026-11-23T20:22:47Z",
  "daysShown": 5,
  "adUrl": "https://adstransparency.google.com/advertiser/AR14248386603834671105/creative/CR08016618211023781889?region=BR",
  "previewUrl": "https://displayads-formats.googleusercontent.com/ads/preview/content.js?...",
  "imageUrl": null,
  "domain": "magazineluiza.com.br",
  "region": "BR",
  "input": "magazineluiza.com.br",
  "searchType": "domain",
  "totalAdsRange": "10000-20000",
  "status": "ok"
}
```

A line with no ads:

```json
{"input": "naoexiste-xyz-8812.com.br", "status": "no_results", "error": "No ads found for this domain in region BR"}
```

**About the dates:** `firstShown` and `lastShown` are the first and last time the ad was shown **in any country**, as Google returns them in the ad list. The country filter decides which ads come back (only ads shown in that country). `daysShown` counts the days the ad was shown; it equals the span between the two dates for ads that run every day, and is lower for ads that paused.

## Pricing

| Event | Free plan | Bronze | Silver | Gold and up |
|---|---|---|---|---|
| Ad delivered | $0.0015 | $0.001 | $0.0009 | $0.0008 |

No start fee. Set a maximum cost per run in the Apify console, or use `maxAdsPerAdvertiser`, and the Actor stops cleanly.

## FAQ

**Do I need a Google account?** No. The Transparency Center is public.

**How fast is it?** About 1 second per 100 ads. 1,000 ads of one advertiser took 10 seconds in our tests.

**A name matched the wrong company.** Names can match several advertisers. The Actor picks the one with the most ads whose name contains every word you typed. For an exact match, use the advertiser ID (`AR...`, it is in the advertiser page link) or the domain.

**Is it legal?** Web scraping is legal if you are extracting publicly available data. The Actor reads only the public Transparency Center that Google publishes for anyone. You are responsible for how you use the data.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~google-ads-transparency-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"advertisers": ["mercadolivre.com.br"], "region": "BR", "maxAdsPerAdvertiser": 20}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/google-ads-transparency-scraper").call(run_input={"advertisers": ["mercadolivre.com.br"], "region": "BR", "maxAdsPerAdvertiser": 20})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add google-ads-transparency-scraper "https://mcp.apify.com?tools=pomlabs/google-ads-transparency-scraper" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=google-ads-transparency-scraper)
