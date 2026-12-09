# OSM Hashtag Tracker

A single-page dashboard that tracks OpenStreetMap changesets by hashtag over a date range.

- Add up to 5 hashtags. A trailing `*` is a wildcard, for example `#hotosm-project-*`.
- Pick a date range and group by day or week.
- See changesets, mappers and edits over time, a comparison table, top mappers and the latest changesets.
- **Example data** mode works offline with generated numbers.
- **Live OSM API** mode loads real public changesets for one area from `api.openstreetmap.org`.

There is no build step and no dependencies. The whole app is `index.html`.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish on GitHub Pages

1. Put `index.html` and `README.md` in a new GitHub repository.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and the `/ (root)` folder, then save.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Using live mode

1. Switch **Data source** to **Live OSM API**.
2. Enter an area as `min lon, min lat, max lon, max lat`.
3. Set the dates and press **Load changesets**.
4. Add or remove hashtags freely. The filtering happens in the page after loading.

Limits:

- The OSM API cannot search by hashtag, so the page loads changesets for the area and filters them itself.
- One load reads at most 3,000 changesets (30 requests of 100). Narrow the dates or the area if it stops early.
- Only changesets that carry at least one hashtag are kept. Hashtags come from the `hashtags` tag and from `#words` in the changeset comment.
- Please keep the number of loads reasonable. This uses the public OSM API.

## Next steps

For worldwide hashtag totals without choosing an area, replace the `loadLive` function in `index.html` with calls to a stats service such as HeiGIT's ohsomeNow stats. Check that service's documentation and terms first.
