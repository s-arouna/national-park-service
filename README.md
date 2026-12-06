# National Park Service redesign

A design project by Samad Arouna. It takes stories from the National Park Service website and reorganizes them into four topics a visitor can browse: **Environment, People, Animals and History.** It was first built in 2019 for an introductory web design course and was redesigned in 2026.

> This is a design project, not an official website. It is not affiliated with or endorsed by the National Park Service. The text comes from public pages on [nps.gov](https://www.nps.gov).

## Design

- **Signage as the visual language.** Page titles are set on plates modeled on routed wooden park signs. Everything else stays quiet so the photography leads.
- **Trail blazes for topics.** Each topic has its own blaze color (moss, ochre, rust, slate), used in the menu, on topic pages and on every story.
- **Type.** Overpass, a typeface based on the lettering of US highway signs, for headings and navigation. Source Serif 4 for reading.
- **Light pages.** Photos are resized WebP files in two sizes (800 and 1600 px) and load lazily. There is no JavaScript.

## How it's built

A static [Jekyll](https://jekyllrb.com) site, deployed on Vercel.

| Path | What it holds |
| --- | --- |
| `_stories/` | One Markdown file per story, with its topic, photo, alt text and summary in the front matter |
| `_data/categories.yml` | The four topics: name, blaze color, cover photo and intro |
| `_data/notes.yml` | Short field notes shown on topic pages without a page of their own |
| `_layouts/` | Page templates: `home`, `category`, `story` and the shared `default` |
| `assets/` | Stylesheet, favicon and photos |

To add a story, create a new file in `_stories/` with `title`, `topic`, `order`, `image`, `alt` and `summary`. It appears on its topic page automatically.

### Run it locally

```sh
bundle install
bundle exec jekyll serve
```
