# FindMeWorker
**How can someone compare nearby tradespeople without seeing exactly where they live?**

[Open the directory](https://findmeworker.com) · Santa Maria, Bulacan pilot · Next.js, TypeScript, Supabase/PostGIS, Leaflet, Sharp

I designed and built a directory for residents looking for a local tradesperson. A resident can compare rates, distance and work samples before contacting someone. Workers can publish a visual portfolio without publishing a home address.

## Try the search

1. Open the map and choose a trade. At the time of my walkthrough, the pilot listed four workers and filtering for electricians returned one.
2. Compare the highlighted area with the distance in the results. Both are approximate.
3. Open a portfolio to see work samples. Switch to another trade or reset the filter. If no one matches, the page offers a way back to the full directory.

![A trade filter with no matches and a reset action in the Santa Maria pilot](directory.png)

*An empty result is different from a failed request. This screen keeps the selected trade and gives the visitor a way to recover. Screenshots omit individual worker profiles.*

## How the data moves

```mermaid
flowchart LR
  A[Worker saves location] --> B[Private coordinates]
  A --> C[Approximate public point]
  C --> D[PostGIS nearby search]
  E[Photos] --> F[WebP previews]
  F --> D
  D --> G[Map and result cards]
```

### Location privacy

I store exact coordinates separately with owner-only access through row-level security. The public search works from a displaced location. I persist that point instead of generating a fresh random point for each page view. The trade-off is that distances are estimates. The map shows an area rather than suggesting a house number. Approximation reduces exposure but cannot make someone anonymous, especially if a photo includes identifying features.

### One search for the map and cards

A PostGIS query returns nearby workers and up to three preview photos per result. That avoids a separate photo-list request for every card. The response contains more data per listing, so I limit the preview count and keep the rest for the portfolio.

### Photos on slower connections

I generate 320-pixel WebP thumbnails with Sharp and strip embedded metadata. The directory uses smaller images for browsing. A visitor can open the portfolio when detail matters.

### Thumbnail size check

I compared HTTP Content-Length for three matched full-size WebP images and the thumbnails served in the directory. Together they were 85,682 bytes at full size and 16,916 bytes as thumbnails. That is about 80% fewer bytes for those three images. It is a small production sample.

### How I check the design

| Scenario | Expected result |
| --- | --- |
| Browse without an account | Search and public portfolios open |
| Reload an unchanged listing | The approximate public point stays stable |
| Change a trade filter | Markers and cards reflect the same set |
| No results | The selected trade and reset action remain visible |

The first, third and fourth behaviors were checked in a browser during this walkthrough. The location design was reviewed in the implementation. These are functional checks, not a security audit.

## Worker entry

![Separate worker sign-in and public browsing paths](worker-entry.png)

The implementation repository remains private. This public case study contains design decisions and product screenshots only.
