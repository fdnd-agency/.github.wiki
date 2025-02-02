* 1 tab – voor indentation.
* Gebruik single quotes in `content`, volg in CSS selectoren HTML: ✅`[style*="button-"] {}`, ❌`[style*='button-'] {}`
* Volg waar mogelijk de volgorde van de HTML in je CSS sheet
* Werk van generiek naar specifiek
* Maak zoveel mogelijk gebruik van de __[cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade)__ en __[inheritance](https://developer.mozilla.org/en-US/docs/Web/CSS/Inheritance)__, en gebruik __utility classes__ om onnodig herhaling van code te voorkomen (DRY)
* Maak slim gebruik van __[pseudo-private custom properties](https://lea.verou.me/blog/2021/10/custom-properties-with-defaults/)__ voor nettere code
* gebruik kebab-case voor de naamgeving van classes en id's
* gebruik __[container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)__ voor __width-based breakpoints__, gebruik __[media queries](https://css-tricks.com/a-complete-guide-to-css-media-queries/)__ voor de rest (type, user-preferences, color, etc)