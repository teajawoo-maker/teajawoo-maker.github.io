# Hotel Stay Deals

English hotel price guides published as static pages on GitHub Pages.

- Live URL: https://teajawoo-maker.github.io/hotel-stay-deals/
- Guide 1: https://teajawoo-maker.github.io/hotel-stay-deals/guides/osaka-budget-hotels-16-january-2027.html
- Guide 2: https://teajawoo-maker.github.io/hotel-stay-deals/guides/osaka-5-star-hotels-16-january-2027.html
- Sitemap: https://teajawoo-maker.github.io/hotel-stay-deals/sitemap.xml

## Prices and links (as of 2026-12-16)

- All prices are USD totals for 1 room, 2 adults, 1 night, taxes and fees included, read from
  Trip.com's English (locale=en-US, curr=USD) listing and hotel pages on 2026-12-16.
- Compare dates: Sat 2027-01-16, Sat 2027-01-23, Sat 2027-02-06 (Chinese New Year day).
- Trip.com links use the required English link format:
  `https://www.trip.com/hotels/detail/?hotelId=<id>&cityId=219&checkIn=<date>&checkOut=<date+1>&adult=2&crn=1&curr=USD&Allianceid=5735213&SID=<SID>&locale=en-US&trip_sub3=D22252190&trip_sub1=hotelstaydeals`
- **Tracking ID is a representative one, not a site-specific ID yet.** `SID=337645050`
  (traveldealnotes) is used for all Trip.com links until a dedicated Trip.com SID is issued for
  this GitHub Pages site. After registration, replace `SID=337645050` across
  `index.html` and `guides/*.html` (site-wide find and replace) and update this file.
- No Agoda links are used yet: the site has no Agoda `cid` of its own. When one is issued, the
  required English format is
  `https://www.agoda.com/en-us/<hotel-slug>/hotel/osaka-jp.html?cid=<cid>&checkIn=<date>&los=1&adults=2&rooms=1&currencyCode=USD`.

## Regenerating

`work-ghpages/build_site.py` builds the HTML from `work-ghpages/osaka-prices.json`
(Trip.com totals captured 2026-12-16). Re-run `python3 tools/validate_post.py --lang en` on each
generated page before publishing.
