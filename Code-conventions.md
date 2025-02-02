## Algemeen

### Naamgeving
* Gebruik betekenisvolle namen voor classes, id's, variables en function namen.
* Gebruik kebab-case voor classes, css variabelen en ids in HTML en CSS
* Gebruik camelCase in Javascript voor JS variabelen en functies.
* Gebruik altijd Engels in naamgeving in code!
* Wees consistent in naamgeving
* Schrijf je classes, ids, functienamen en variabelen uit, je hoeft geen afkortingen te gebruiken, daar zijn minifiers voor.

```css
/* ✅ header-trigger beschrijft wat het element doet */
/* ✅ de --primary-color var naam is beschrijvend */
.header-trigger {
  --primary-color: hotpink;
}
```
```css
/* ❌ button naam is niet beschrijvend, btn kan gewoon voluit geschreven worden voor duidelijkheid */
/* ❌ color-1 is geen beschrijvende css var naam */
/* ❌ kleur-2 is niet beschrijvend en niet in het Engels */
.btn-1 {
  --color-1: hotpink;
  --kleur-2: hotpink;
}
``` 
```html
<!-- ✅ id en class name gebruiken kebab case en beschrijven wat het element doet -->
<form id="contact-form" class="contact-form"></form>
```
```html
<!-- ❌ camelCasing in class en id naam, in HTML gebruiken we kebabcase -->
<!-- ❌ my form is geen beschrijvende class  -->
<form id="contactForm" class="myForm"></form>
```
```html
<!-- ❌ wees consistent in het aanhouden van naming practices (.button-primary en .button--secondary) -->
<button class="button-primary">Submit</button>
<button class="button--secondary">Submit</button>
``` 
```js
// ✅ moderne functie notering
// ✅ camelCase
// ✅ beschrijvende naam
const initHeader = () => {} 
```
```js
// ❌ PascalCase
MyFunction() {} // 
```
```js
// ❌ gebruik van var, gebruik const of let
var initHeader = () => {} 
``` 