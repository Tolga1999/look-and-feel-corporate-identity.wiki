## Styleguide
Voor deze deeltaak heb ik gebruik gemaakt van de styleguide, ik heb de stof doorgenomen van de workshop over "custom properties" en gekeken naar de volgende bron: [MDN custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties).

## Code
De variabelen zijn gemaakt in de root en toegepast op classes, de meeste waardes van de variabelen gaan over de kleuren en fonts. Ik vind zelf dat ik meer variabelen moet maken voor specifieke elementen bijvoorbeeld `--text-color-white`.

``` CSS
/* Custom properties */
:root {
  --blue: #333467;
  --orange: #F26F21;
  --grey: #727272;
  --light-grey: #9191ae;
  --white: #ffffff;
  --form-background-color: #D6D6E1;
  --font-arial: 'Arial', 'Helvetic', 'sans-serif';
}
```
Toepassing van de variabelen op de classes:
``` CSS
header {
  display: flex;
  flex-direction: column;
  align-items: center;
  position: fixed;
  background-color: var(--blue);
  width: 20%;
  height: 100%;
  border-right: var(--orange) solid 5px;
  padding-top: 50px;
  color: var(--white);
}
```
## Structuur CSS
Voor beter structuur binnen CSS maak ik al een lange tijd gebruik van de volgende "regels":

* comments met korte uitleg (als dit nodig is)
* CSS van boven naar beneden schrijven (net zoals HTML)
* Scheiding comments tussen onderdelen styling.

Al deze onderdelen bieden mij structuur en overzicht (ook voor andere ontwikkelaars die mijn code willen bestuderen).

_Voorbeeld comments met korte uitleg:_
``` CSS
html {
  /* padding-top toegevoegd door de fixed header (het valt er anders achter) */
  scroll-padding-top: 13vh;
  scroll-behavior: smooth;
}
```
_Voorbeeld scheiding comments tussen onderdelen:_
``` CSS
/* HEADER */
.fotos-header-onderdeel-desktop {
  width: 50vw;
  margin: 0;
}

/* HEADER END */

/* LOGO */
.container-logo-img {
  display: flex;
}

.container-logo-img img {
  max-width: 15rem;
  height: auto;
}

/* LOGO END */
```

## Media Queries
Ik heb vooral media queries gebruikt voor de leertaak "look-and-feel-corporate-identity". Ik heb voor deze deeltaak gebruik gemaakt van een klein beetje media queries en ik heb ook een beetje zitten testen met container queries (container queries lijken op media queries maar baseren de breakpoint op het element zelf in plaats van de viewport).

_Hieronder een voorbeeld van media queries:_
``` CSS
/* MEDIA QUERY VOOR HELE PAGINA */
@media (max-width: 60em) {
  header {
    display: none; /* navigatie wordt voor nu uitgezet */
  }

  main {
    margin: 2%;
    margin-bottom: 3vh;
  }

  section {
    margin: 0;
  }

  img{
    display: flex;
    flex-direction: column;
  }
}
/* MEDIA QUERY END */
```

_Hieronder een kleine voorbeeld van container queries:_

``` HTML
  <section class="section-introduction">
    <h1 class="h1-introduction">Styleguide Plantswap V1.0 (CUSTOM PROPERTIES)</h1>
    <p class="p-introduction-second">Dit komt door container queries!</p>
    <p>Dit is de styleguide gemaakt voor Plantswap. Een living styleguide biedt consistentie tussen merkuitingen, het
      is een referentiekader voor je team en nieuwe ontwerpers/developers kunnen sneller aan de slag met een goede
      merkreferentie.
    </p>
    <p>
      Belangrijke punten:
      <ul class="important-introduction">
        <li>Het is naslagwerk, dus makkelijk en snel.</li>
        <li>Een merk ontwikkelt, dus moet de styleguide up-to-date gehouden worden.</li>
      </ul>
    </p>
  </section>
```

``` CSS
/* CONTAINER QUERY (gebaseerd op elementen) */
.section-introduction{
  container-type: inline-size;
}

/* of max-width: 600px */
@container (width <= 600px){

  .h1-introduction{
    display: none;
  }

  .p-introduction-second {
    opacity: 1;
    color: var(--orange);
    animation: h1 2s infinite;
  }

  .p-introduction-second:hover {
    transform: scale(1.5);
  }
}

/* CONTAINER QUERY END */

@keyframes h1 {
  50% {color: green;}
  100% {color: red;}
}
```

## Container queries live test
Hieronder de link om container queries live te testen: 

https://tolga1999.github.io/look-and-feel-custom-properties/
