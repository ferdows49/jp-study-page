# jp-study-page

A small page engine for Japanese (N4) study in Bangla: kanji cards with stroke order, a listening player, and a timed exam page.

The host page defines `TITLE`, `STEP`, `LOG`, `MINUTES`, `WORDS`, `KANJI`, `LISTEN`, `EXAM` and `DAY`, then loads `page.js`. `LOG` is an optional endpoint: on submit, the page POSTs the results there as JSON.

```html
<script src="https://cdn.jsdelivr.net/gh/ferdows49/jp-study-page@main/page.js"></script>
```

Credits: stroke data from [KanjiVG](https://kanjivg.tagaini.net) (CC BY-SA 3.0, Ulrich Apel), loaded at run time; icons from Tabler Icons (MIT); kana input by WanaKana (MIT).
