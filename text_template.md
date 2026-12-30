<!-- Title of the text -->
# Title
<!-- <!-- Info section: This section contains all information of the exhibition(s)/ film(s)/ Music (shows)/ design item(s) the text is writing about. Each info block is JSON. Every name is split by language: "tc" (Traditional Chinese), "sc" (Simplified Chinese), "en" (English / original Latin-script name). Leave out a language that has no name (do not write an empty string); dates and years stay plain strings. Inside a value, write a double quote as \". No comma after the last item. See content_rules.md §4.2. -->

<!-- (1) IF the text is about exhibition(s), it needs to include these fields: Exh, ExhPeriod, Venue, Artists, Curators (#optional) -->
```json
{
  "Exh": { "tc": "ExhTC", "sc": "ExhSC", "en": "ExhEN" },
  "ExhPeriod": "ExhStartDate - ExhEndDate",
  "Space": { "tc": "SpaceTC", "sc": "SpaceSC", "en": "SpaceEN" },
  "Artists": [
    { "tc": "Artist1TC", "sc": "Artist1SC", "en": "Artist1EN" },
    { "tc": "Artist2TC", "sc": "Artist2SC", "en": "Artist2EN" },
    { "tc": "Artist3TC", "sc": "Artist3SC", "en": "Artist3EN" }
  ],
  "Curators": [
    { "tc": "Curator1TC", "sc": "Curator1SC", "en": "Curator1EN" },
    { "tc": "Curator2TC", "sc": "Curator2SC", "en": "Curator2EN" },
    { "tc": "Curator3TC", "sc": "Curator3SC", "en": "Curator3EN" }
  ]
}
```
<!-- (2) IF the text is about a film, it needs to include these fields: Film, FilmYear, Directors -->
```json
{
  "Film": { "tc": "FilmTC", "sc": "FilmSC", "en": "FilmEN" },
  "FilmYear": "FilmYear",
  "Directors": [
    { "tc": "Director1TC", "sc": "Director1SC", "en": "Director1EN" },
    { "tc": "Director2TC", "sc": "Director2SC", "en": "Director2EN" }
  ]
}
```
<!-- (3) IF the text is about a music show or performance, it needs to include these fields: Perf, PerfDay (#optional), Venue (#optional) Artists -->
```json
{
  "Perf": { "tc": "PerfTC", "sc": "PerfSC", "en": "PerfEN" },
  "Venue": { "tc": "VenueTC", "sc": "VenueSC", "en": "VenueEN" },
  "PerfDay": "PerfDay",
  "Artists": [
    { "tc": "Artist1TC", "sc": "Artist1SC", "en": "Artist1EN" },
    { "tc": "Artist2TC", "sc": "Artist2SC", "en": "Artist2EN" },
    { "tc": "Artist3TC", "sc": "Artist3SC", "en": "Artist3EN" }
  ]
}
```
<!-- (4) IF the text is about an album, it needs to include these fields: Album, AlbumYear, Artists -->
```json
{
  "Album": { "tc": "AlbumTC", "sc": "AlbumSC", "en": "AlbumEN" },
  "AlbumYear": "AlbumYear",
  "Artists": [
    { "tc": "Artist1TC", "sc": "Artist1SC", "en": "Artist1EN" },
    { "tc": "Artist2TC", "sc": "Artist2SC", "en": "Artist2EN" },
    { "tc": "Artist3TC", "sc": "Artist3SC", "en": "Artist3EN" }
  ]
}
```
<!-- (5) IF the text is about a design piece, it needs to include these fields: DesignItem, DesignYear, Designers -->
```json
{
  "DesignItem": { "tc": "DesignItemTC", "sc": "DesignItemSC", "en": "DesignItemEN" },
  "DesignYear": "DesignYear",
  "Designers": [
    { "tc": "Designer1TC", "sc": "Designer1SC", "en": "Designer1EN" },
    { "tc": "Designer2TC", "sc": "Designer2SC", "en": "Designer2EN" }
  ]
}
```
<!-- (6) There could be other possible formats. Please flat it if there are something missing. -->

<!-- in case the text is referring to 2 or more exhibitions, or films, or etc., add one separate ``` block per exhibition (do not merge them into one block) -->
<!-- ```json
{ "info": { "tc": "infoTC", "sc": "infoSC", "en": "infoEN" } }
``` -->

<!-- divider to start the main text -->
---
<!-- Main text: the paragraphs and images layout below depends on each text content. The style follow straightly that of .md files' style https://github.com/adam-p/markdown-here/wiki/markdown-cheatsheet -->
 
###### ▼ Caption as cition of banner.jpg
![image](./img/banner.jpg)

### Subtitle 1
Para1
<!-- for all images in the text, citation is needed, as in H6 -->
 
###### ▼ Caption as cition of img1.jpg
![image](./img/img1.jpg)

###### ▼ Caption as cition of img2.jpg
![image](./img/img2.jpg)

### Subtitle 2
Para2
<!-- for all quotes and direct in-text citaions, use blockquote-->
> quote[^1]

>### *Quote as Subtitle 3* — someone (Year)
Para3[^2]

###### ▼ Caption as cition of img3.jpg
![image](./img/img3.jpg)

### Subtitle 4
Para4 [^3]

<!-- Footnote: Optional. This section is for footnotes -->
---
[^1]: ref1
[^2]: ref2
[^3]: ref3

<!-- Reference List: this part is compulsory if there is any reading reference or any artworks. All citations should be in Harvard style citation. 
- Citation Examples for Artworks
-- Artworks in Chinese title (TC/SC): 藝術家（年份）。《藝術品名稱》。〔媒介〕。藝術空間，城市。
-- Artworks in English title (EN): Artist, A. (Year) *Title of the work*. [Medium]. Venue, City. 
*keep ascending order of last name of the artist
-->
---
#### 參考目錄 Reference List
1. Citation 1  
2. Citation 2  
3. Citation 3  
...

<!-- publish date: in yyyy-mm-dd; the "_" acts as a short divider -->
_  
(pub.date)  
<!--post notes: this part is optional and will be written personally by author-->
*notes  

