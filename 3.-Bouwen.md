## Hoe werkt het?
Je klikt op de knop "locatie" wat ervoor zorgt dat de pop up "triggered" en tevoorschijn komt bovenop de huidige scherm. De Google maps wordt getoond met de hulp van `<iframe>` dit is een export van Google zelf. Tot slot heeft de pop up een titel, zo weet je wat het precies inhoudt. 

## Code
Ik heb gebruik gemaakt van HTML, CSS en JS. De volgende onderdelen zijn belangrijk voor de pop up functie:

De "location" div staat standaard uit en wordt getoond met de hulp van JS en CSS, verder zie je `<iframe>` wat een export is van Google maps zelf.
``` HTML
 <div class="location">
        <div class="h2-button-location">
            <h2>Locatie Plant Swap</h2>
            <button class="close-location" onclick="closeLocation()"><svg xmlns="http://www.w3.org/2000/svg"
                    class="icon icon-tabler icon-tabler-x" width="32" height="32" viewBox="0 0 24 24" stroke-width="1.5"
                    stroke="#ffffff" fill="none" stroke-linecap="round" stroke-linejoin="round">
                    <path stroke="none" d="M0 0h24v24H0z" fill="none" />
                    <line x1="18" y1="6" x2="6" y2="18" />
                    <line x1="6" y1="6" x2="18" y2="18" />
                </svg>
            </button>
        </div>
        <iframe
            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2897.715133085179!2d4.923210197410937!3d52.35812027808528!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x47c60976cd336d71%3A0x6610b420a3c48f0e!2sLinnaeusstraat%2044%2C%201092%20CL%20Amsterdam!5e0!3m2!1snl!2snl!4v1669936471023!5m2!1snl!2snl"
            width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy"
            referrerpolicy="no-referrer-when-downgrade">
        </iframe>
    </div>
```

De twee belangrijke CSS classes zijn `.location` en `.locationOn`, de class `.locationOn` wordt toegevoegd (toggled) aan de class `.location` en weer verwijderd met JS. Verder wordt de positie van `.location` veranderd met ` transform: translateX(25vw);`, dit zorgt ervoor dat de maps container buiten de viewport valt. De maps container wordt weer teruggezet naar zijn originele positie binnen de class `.locationOn`. Tot slot zit er nog een transition in de class `.location` om de transitie vloeiend te maken. 
``` CSS
.location{
    opacity: 0;
    visibility: hidden;
    transform: translateX(25vw);
    background-color: var(--primary-color-blue);
    color: var(--text-color-white);
    display: flex;
    flex-direction: column;
    position: fixed;
    z-index: 2;
    bottom: 0;
    right: 0%;
    display: flex;
    justify-content: flex-end;
    width: 100%; /* nu heeft het aan beide kanten 1% ruimte */
    max-width: 400px;
    transition: ease 0.5s;
}

.locationOn{
    opacity: 1;
    visibility: visible;
    transform: translateX(0vw);
}

```

In Javascript wordt de class `.locationOn` toegevoegd aan de class `.location`, je kan de link verder "togglen" en de location map weer uitzetten.
``` JS
// LOCATION MAP
// show location on map
let map = document.querySelector('.location');
  function locationShow(){
    map.classList.toggle('locationOn');
  }
// close location map
let locationButton = document.querySelector('.close-location');
function closeLocation(){
    map.classList.remove('locationOn');
}
```
## Uitkomst
<img src="https://user-images.githubusercontent.com/112855878/205623825-319e35b3-050f-4b81-a510-8cb21b88112b.png" width="22%">
<img src="https://user-images.githubusercontent.com/112855878/205623890-d59b8ffa-112b-4bc1-a092-953f7750d3c4.png" width="22%">
<img src="https://user-images.githubusercontent.com/112855878/205623917-1324eac5-14a8-4946-9456-f03941a6345e.png" width="22%">
