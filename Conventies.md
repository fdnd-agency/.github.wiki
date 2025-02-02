## Workflow conventies


### Commit early and often, push once a day 
_"Committing often is very useful. It’s useful to commit every time you write code that you want to keep. You can even use temporary commits with messages such as "wip" (work in progress)."_

[Commit early and often, push once (a day)](https://programmingduck.com/articles/version-control-commit-early-push-once)

De afspraak is dat de ieder lid van een team elke dag (waarop aan het teamproject wordt gewerkt) een pull request doet naar de _fdnd-agency/release-candidate branch_ van hun project. De docenten / co-teachers reviewen de pull requests. 

### The Girl / Boy Scout Rule
_"The Boy Scout Rule advocates for continuous improvement in code quality with each change made. Rather than waiting for designated cleanup periods, developers strive to leave the codebase better than they found it, even if it’s just a small enhancement."_

[The Girl / Boy Scout Rule in Software Development](https://medium.com/@mas-al/the-boy-scout-rule-in-software-development-f94a11c5cfa1)


### Commit strategy

At FDND Agency, because of Semantic Versioning, we use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/).
Conventional commit is a specification, a set of rules that have to be followed when writing commit messages.

**Examples:**
* feat: A new feature
* fix: A bug fix
* docs: Documentation only changes
* style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* refactor: A code change that neither fixes a bug nor adds a feature
* perf: A code change that improves performance
* test: Adding missing or correcting existing tests
* chore: Changes to the build process or auxiliary tools and libraries such as documentation generation

Optionally use the [use gitmoji in commit messages](https://gitmoji.dev/) commit strategy as a visual add-on for conventions commits 😍

**Example:**
feat: A new feature ✨

#### Bronnen
* [Automating Versioning and Releases Using Semantic Release](https://medium.com/agoda-engineering/automating-versioning-and-releases-using-semantic-release-6ed355ede742) 
* [use gitmoji in commit messages](https://gitmoji.dev/)  

### Pull Request
* Write small PR's
* Review your own PR first
* Provide context and guidance

#### Bron
[Helping others review your changes](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/helping-others-review-your-changes)


### Write a good README.md
_"Have you ever wondered what makes a good README? The kind that stands out, draws you in, and most importantly, helps you understand the project?"_

[How to write a perfect readme for your GitHub project](https://dev.to/mfts/how-to-write-a-perfect-readme-for-your-github-project-59f2)

### Change log

In the change log (CHANGELOG.md) notable changes in a project are document on a daily basis. Notable changes can; new features, bug fixes, and updates. It helps developers track the project's progress over time. 
**example**

```md
# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]
### Added
- Feature description

### Changed
- Modification description

### Fixed
- Bug fix description

## [1.2.0] - 2024-01-31
### Added
- New API endpoint for user authentication.
- Dark mode support in UI.

### Changed
- Updated dependencies to the latest versions.

### Fixed
- Fixed broken navigation on mobile.

## [1.1.0] - 2023-12-15
### Added
- Introduced a search bar feature.

```

### Semantic versioning
1. MAJOR version is incremented when you make any breaking change
2. MINOR version is incremented when you add a new feature/functionality
3. PATCH version is incremented when you make bug fixes
...


<!--
### ToDo
Add to boksa
-->

## Code conventions

### Algemeen

#### Naamgeving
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


### HTML
* Gebruik gestructureerde en [semantische HTML](https://developer.mozilla.org/en-US/docs/Glossary/Semantics)
* Nest content niet onnodig diep. Voorkom te diepe nesting van section elementen en daarmee gepaarde heading levels. Link waar nodig liever naar een andere url met meer informatie
* Maak gebruik van ingebouwde features van HTML (bijvoorbeeld de krachtige form validation van formulier elementen)
* 1 tab – voor indentation.
* Dubbele quotes voor attributen
* [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)


### CSS
* 1 tab – voor indentation.
* Gebruik single quotes in `content`, volg in CSS selectoren HTML: ✅`[style*="button-"] {}`, ❌`[style*='button-'] {}`
* Volg waar mogelijk de volgorde van de HTML in je CSS sheet
* Werk van generiek naar specifiek
* Maak zoveel mogelijk gebruik van de __[cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade)__ en __[inheritance](https://developer.mozilla.org/en-US/docs/Web/CSS/Inheritance)__, en gebruik __utility classes__ om onnodig herhaling van code te voorkomen (DRY)
* Maak slim gebruik van __[custom properties](https://techhub.iodigital.com/articles/going-beyond-constants-with-custom-properties)__ voor nettere code
* gebruik kebab-case voor de naamgeving van classes en id's
* gebruik __[container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)__ voor __width-based breakpoints__, gebruik __[media queries](https://css-tricks.com/a-complete-guide-to-css-media-queries/)__ voor de rest (type, user-preferences, color, etc)



### JavaScript
* Gebruik moderne JavaScript (geen vars, geen jQuery)
* 1 tab – voor indentation.
* Single quotes voor strings
* Geen ongebruikte variabelen of functies
* Gebruik veel comments
* Gebruik een vaste indeling van code per [scope](https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/scope-closures/README.md) en maak daarbij gebruik van het JavaScript principe [hoisting](https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/scope-closures/ch5.md#when-can-i-use-a-variable):

#### preferred coding style

```js
// 1. declare all variables for the specific scope



// 2. all code logic



// 3. function declarations 

```


### SvelteKit

* Probeer het gebruik van :global in CSS te vermijden, plaats waar nodig style rules in een global stylesheet en/of gebruik pseudo-private custom properties.
* Fetch data altijd via een `+page.server.js` bestand
* Vermijd het te diep nesten van componenten (3 levels max?)
* Geef alleen benodigde data door aan componenten
* Manipuleer waar mogelijk data op de server (in `+page.server.js`)
* Gebruik `object destructuring` om je template code clean te houden
* Gebruik betekenisvolle namen voor componenten / functions / variables / css classes
* Zet in `+page.svelte` files geen losse HTML, maar deel de code op in logische componenten, bijvoorbeeld:

```JavaScript
<script>
  import Semesters from "$lib/organisms/Semesters.svelte"
  import Program from "$lib/molecules/Program.svelte"
  
  let { data } = $props()
  const { title, subtitle, content, semesters } = data
</script>

<Program {title} {content} />
<Semesters {semesters} {subtitle} />
```