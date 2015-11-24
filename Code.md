**23.11.15**
>
- minimale Implementierung
- Mittels JQuery wird die Tabelle des Stundenplans ausgelesen, zunaechst nur der von der OG3
- Struktur wird nicht erkannt

**24.11.15**
>
- erstellen einer struktur der html-tabelle(n)
- auslesen des plans in json-objekte
- intensive Problemrecherche: wie navigiert man durch die Kursauswahl bei der Stundenplanabfrage?
  - ~~[AJAX / cross domain jsonp](https://stackoverflow.com/questions/15005500/loading-cross-domain-html-page-with-ajax/17299796#17299796)~~
  - Problem: [Same-origin policy](https://en.wikipedia.org/wiki/Same-origin_policy)