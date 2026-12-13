# Days of Green website

The page at daysofgreen.de. Its content lives in the files under `_data/`;
every push to `main` rebuilds and publishes the page, and it is also rebuilt
once a night.

## What to edit

| To change | Edit |
| --- | --- |
| Gigs | `_data/gigs.yml` |
| YouTube videos | `_data/videos.yml` |
| Any wording on the homepage | `_data/text.yml` |
| Song chips | `_data/songs.yml` |
| Hero photos | `_data/photos.yml`, image files in `img/` |
| Booking form address, social links | `_data/contact.yml` |
| Impressum and Datenschutz | `impressum.html` |

Each file starts with a comment that explains its format.

## Behaviour

- Gigs are sorted by date. A gig is removed the day after it took place: the
  nightly rebuild drops it, and the page itself hides gigs that have passed
  since the last build.
- With no upcoming gig, the gigs section shows the "no gigs" text and the
  round "next gig" badge in the hero is hidden.
- With no videos, the video section and its menu link are hidden.
- A video only loads from YouTube after a click on its play button.
- Social links with an empty `url` are not shown.

## Preview on your own computer

```bash
cd days-of-green
bundle install
bundle exec jekyll serve
# http://localhost:4000
```
