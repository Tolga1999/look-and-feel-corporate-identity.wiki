## Styleguide
Voor deze deeltaak heb ik gebruik gemaakt van de styleguide.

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
Voor beter structuur binnen CSS maak ik al een lange tijd gebruik van de volgende dingen:

* comments met korte uitleg (als dit nodig is)
* CSS van boven naar beneden schrijven (net zoals HTML)
* Scheiding comments tussen onderdelen styling.

Al deze onderdelen geven mij beter overzicht en.

## Media Queries
