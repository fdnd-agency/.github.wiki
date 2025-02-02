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