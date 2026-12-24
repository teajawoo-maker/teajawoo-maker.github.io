# Hotel Stay Deals

English hotel price guides published as static pages on GitHub Pages.

- Live URL: https://teajawoo-maker.github.io/hotel-stay-deals/
- Guide 1: https://teajawoo-maker.github.io/hotel-stay-deals/guides/osaka-budget-hotels-16-january-2027.html
- Guide 2: https://teajawoo-maker.github.io/hotel-stay-deals/guides/osaka-5-star-hotels-16-january-2027.html
- Dataset: https://teajawoo-maker.github.io/hotel-stay-deals/guides/jan-2027-hotel-rate-benchmark.html
- Detail-page check (2026-12-25): https://teajawoo-maker.github.io/hotel-stay-deals/guides/hidden-hotel-costs-january-2027.html
  (CSV: guides/hidden-hotel-costs-january-2027.csv) — listing vs detail-page totals, check-in deposits,
  local taxes and closures; no affiliate links.
- Sitemap: https://teajawoo-maker.github.io/hotel-stay-deals/sitemap.xml

## Prices and links (as of 2026-12-16)

- All prices are USD totals for 1 room, 2 adults, 1 night, taxes and fees included, read from
  Trip.com's English (locale=en-US, curr=USD) listing and hotel pages on 2026-12-16.
- Compare dates: Sat 2027-01-16, Sat 2027-01-23, Sat 2027-02-06 (Chinese New Year day).
- Trip.com links use the required English link format:
  `https://www.trip.com/hotels/detail/?hotelId=<id>&cityId=219&checkIn=<date>&checkOut=<date+1>&adult=2&crn=1&curr=USD&Allianceid=5735213&SID=<SID>&locale=en-US&trip_sub3=D22252190&trip_sub1=hotelstaydeals`
- **Dedicated tracking IDs (registered 2026-12-16).** Trip.com site `Hotel Stay Deals (GitHub Pages)` → `SID=338549436` (used on all Trip.com links). Agoda site `Hotel Stay Deals` → `cid=1982056` (registered; no Agoda links in the pages yet). The old placeholder `SID=337645050` has been replaced.
- Agoda links are not used yet; when added, the
  required English format is
  `https://www.agoda.com/en-us/<hotel-slug>/hotel/osaka-jp.html?cid=<cid>&checkIn=<date>&los=1&adults=2&rooms=1&currencyCode=USD`.

## Regenerating

`work-ghpages/build_site.py` builds the HTML from `work-ghpages/osaka-prices.json`
(Trip.com totals captured 2026-12-16). `work-ghpages/build_hidden_costs.py` builds
the hidden-hotel-costs page and CSV from `work-ghpages/hidden_costs_data.py`
(observations recorded 16–25 December 2026). Re-run `python3 tools/validate_post.py --lang en` on each
generated page before publishing.
