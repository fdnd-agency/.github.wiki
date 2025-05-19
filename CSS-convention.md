### Generic 
* 1 tab – for indentation.
* Use single quotes in `content`: 
```html
✅ `[style*="button-"] {}`  
❌ `[style*='button-'] {}`  
```
* Follow HTML order in CSS
* Structure your code from generic to specific
* Take advantage of the __[cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade)__ and __[inheritance](https://developer.mozilla.org/en-US/docs/Web/CSS/Inheritance)__, and use __utility classes__ to prevent code repetition (DRY)
* Use kebab-case in naming classes en id's

### CSS Nesting
Use CSS nesting for more compact code. Always use [PostCSS](https://rodneylab.com/sveltekit-postcss-tutorial/#lipstick-sveltekit-postcss-tutorial-the-css-future-now) to convert nested CSS to flat CSS, since there is no fallback for CSS Nesting.


### Pseudo-Private Custom Properties
Make smart use of  __[pseudo-private custom properties](https://lea.verou.me/blog/2021/10/custom-properties-with-defaults/)__ for more compact and modular code. Tip; combine it with CSS nesting for even more compact code!

**Example:**  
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
```

### Create a rich dynamic color palet with custom properties
By defining variations in `hue` and `saturation` with custom properties, you get a rich color palette, allowing you to use the primary colors with more variations in the interface. This allows you to create better visual hierarchy.

**Example:**  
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
* Use __[container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)__ for __width-based breakpoints__, use __[media queries](https://css-tricks.com/a-complete-guide-to-css-media-queries/)__ for the rest (type, user-preferences, color, etc)
