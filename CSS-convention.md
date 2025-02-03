## Algemene CSS conventions
* 1 tab – voor indentation.
* Gebruik single quotes in `content`, volg in CSS selectoren de HTML: 
```html
✅`[style*="button-"] {}`  
❌`[style*='button-'] {}`  
```
* Volg waar mogelijk de volgorde van de HTML in je CSS sheet
* Werk van generiek naar specifiek
* Maak zoveel mogelijk gebruik van de __[cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade)__ en __[inheritance](https://developer.mozilla.org/en-US/docs/Web/CSS/Inheritance)__, en gebruik __utility classes__ om onnodig herhaling van code te voorkomen (DRY)
* gebruik kebab-case voor de naamgeving van classes en id's

## Custom properties

### Pseudo-Private Custom Properties
Maak slim gebruik van __[pseudo-private custom properties](https://lea.verou.me/blog/2021/10/custom-properties-with-defaults/)__ voor compactere en moduliare code.

**Voorbeeld:**  
```css
button {
    --_opacity: 1;
    --_brdr-color: var(--gold-neutral);
    --_bg-color: var(--gold-lightest);
    --_color: var(--gold-darkest);
    
    border: 3px solid var(--_brdr-color);
    background: var(--_bg-color);
    color: var(--_color);
    opacity: var(--_opacity);

    &:hover,
    &:focus-visible {
        --_brdr-color: var(--green-darkest);
        --_bg-color: var(--green-lightest);
        --_color: var(--green-darkest);
    }
}
``

### Rijk kleurenpalet met custom properties
Door met custom properties variaties in hue en satuaration te definiëren, krijg je een rijke kleurenpalet, waarmee je de primary kleuren met meer variaties in de interface kan gebruiken. Hiermee kan je betere visuel hiërarchie creëren.

**Voorbeeld:**  
```css
/* Base HSL values */
    --red-h: 359;
    --red-s: 100%;

    --green-h: 162;
    --green-s: 100%;

    --gold-h: 51;
    --gold-s: 100%;

    /* Ligntness variations */
    --darkest: 15%;
    --dark: 30%;
    --neutral: 50%; 
    --light: 70%;
    --lightest: 90%;

    /* Red variations using HSL values */
    --red-darkest: hsl(var(--red-h), var(--red-s), var(--darkest));
    --red-dark: hsl(var(--red-h), var(--red-s), var(--dark));
    --red-neutral: hsl(var(--red-h), var(--red-s), var(--neutral));
    --red-light: hsl(var(--red-h), var(--red-s), var(--light));
    --red-lightest: hsl(var(--red-h), var(--red-s), var(--lightest));

    /* Green variations using HSL values */
    --green-darkest: hsl(var(--green-h), var(--green-s), var(--darkest));
    --green-dark: hsl(var(--green-h), var(--green-s), var(--dark));
    --green-neutral: hsl(var(--green-h), var(--green-s), var(--neutral));
    --green-light: hsl(var(--green-h), var(--green-s), var(--light));
    --green-lightest: hsl(var(--green-h), var(--green-s), var(--lightest));

    /* Gold variations using HSL values */
    --gold-darkest: hsl(var(--gold-h), var(--gold-s), var(--darkest));
    --gold-dark: hsl(var(--gold-h), var(--gold-s), var(--dark));
    --gold-neutral: hsl(var(--gold-h), var(--gold-s), var(--neutral));
    --gold-light: hsl(var(--gold-h), var(--gold-s), var(--light));
    --gold-lightest: hsl(var(--gold-h), var(--gold-s), var(--lightest));
```

## Responsive
* gebruik __[container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)__ voor __width-based breakpoints__, gebruik __[media queries](https://css-tricks.com/a-complete-guide-to-css-media-queries/)__ voor de rest (type, user-preferences, color, etc)
