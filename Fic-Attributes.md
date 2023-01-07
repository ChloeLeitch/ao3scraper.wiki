## ao3_api provided attributes
These attributes are provided by [ao3_api](https://github.com/ArmindoFlores/ao3_api/), and are fairly self-explanatory. 

`date_edited, date_published, date_updated, bookmarks, categories, nchapters, characters, complete, comments, expected_chapters, fandoms, hits, kudos, language, rating, relationships, restricted, status, summary, tags, title, warnings, words, collections, authors, series, chapter_titles`

## Custom ao3scraper attributes
These are custom attributes that ao3scraper adds, denoted with a $ sign.

```
$chapters - Combines nchapters and expected_chapters, the same as ao3's chapter formatting. (example: 4/5 chapters)
$latest_chapter - The title of the latest chapter.
```