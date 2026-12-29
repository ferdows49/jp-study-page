# jp-study-page

A small page engine for Japanese (N4) study in Bangla: kanji cards with stroke order, a listening player, and a timed exam page.

The host page defines `TITLE`, `MINUTES`, `KANJI`, `LISTEN` and `EXAM`, then loads `page.js`:

```html
<script src="https://cdn.jsdelivr.net/gh/ferdows49/jp-study-page@main/page.js"></script>
```

Credits: stroke data from [KanjiVG](https://kanjivg.tagaini.net) (CC BY-SA 3.0, Ulrich Apel), loaded at run time; icons from Tabler Icons (MIT); kana input by WanaKana (MIT).
