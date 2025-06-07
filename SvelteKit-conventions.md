## Data
* Fetch data altijd via een `+page.server.js` bestand
* Manipuleer waar mogelijk data op de server (in `+page.server.js`)

## Routes
Een `+page.svelte` route / page component is opgedeeld in componenten.  
Er wordt alleen eventueel data opgehaald en doorgestuurd aan de components.

```JavaScript
<script>
  import { HeroSlider, SlideCards, Agenda, HomeCampus, HomePartners } from '$lib/index.js'
  
  let { data } = $props()

  const { hero, slides, campus, agenda, partners } = data
</script>

<HeroSlider {hero} />
<SlideCards {slides} />
<HomeCampus {campus} />
<Agenda {agenda} />
<HomePartners {partners} />

```

## Componenten
* Gebruik `object destructuring` om je template code clean te houden
* Geef alleen benodigde data door aan componenten
* Vermijd het te diep nesten van componenten (3 levels max)
* Gebruik betekenisvolle namen voor componenten / functions / variables / css classes

* `+page.svelte` components geen losse HTML, maar deel de code op in logische componenten, bijvoorbeeld:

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
## CSS
* Probeer het gebruik van :global in CSS te vermijden, plaats waar nodig style rules in een global stylesheet en/of gebruik pseudo-private custom properties.