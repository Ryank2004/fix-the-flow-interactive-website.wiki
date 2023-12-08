## Inleding

Op Woensdag 6 december was het zo ver, voor het eerst gingen we aan de slag met JS. 
De uitleg van Koop was duidelijk en begreep eigenlijk snel hoe het in elkaar zat.

Toen ik begon met bouwen heb ik de bestaande JavaScript verwijderd van de 2 buttons "aangeboden" en "gezocht".
Deze JavaScript had ik gegenereerd via ChatGpt. De bot gebruikte "if" en "if else". Koop vertelde mij dat dit erg onhandig is en dat je het korter kan schrijven met de manier waarop hij het had uitgelegd, die zie je hier op de foto.

![IMG_0200](https://github.com/Ryank2004/fix-the-flow-interactive-website/assets/25478764/2c3efc04-0abd-46c0-ad26-b815d6601cde)

## Buttons

**CSS** <br>
<br>
De de button tekst moet groen zijn met een groene underline als ze actief zijn. De button "aangeboden" is standaard actief wanneer de website word geopend of word herladen.
```css
/*active class voor de microinteracte
  wordt gebruikt in js*/
  .offered.active, .wanted.active {
    color: var(--third-color); /* Make the text green */
    border-bottom: 3px solid var(--third-color); /* Green underline */
```
**HTML** <br>
<br>
Hieronder in de html zie je dat bij de "offered" button de active class standaard is toegepast.

Omdat ik gebruik maak van 2 buttons waarbij ik verschillende JS wil toepassen kan ik niet gebruik maken van de QuerySelector, want die gebruik je voor elementen. Zoals je ziet heb ik de 2 buttons allebei een eigen ID gegeven zodat je gebruik kan maken van de GetElementById methode. 

```html
<!-- aangeboden en gezocht knoppen. id voor javascript.-->
        <section class="marketplace">
            <button id="offered" class="offered active">
                <h3 tabindex="0">Aangeboden</h3>
            </button>
            <button id="wanted" class="wanted">
                <h3 tabindex="0">Gezocht</h3>
            </button>        
        </section>
```
<br>

**JavaScript** <br>
<br>
Met JavaScript moet ik ervoor zorgen dat als ik op een knop word klik dat de andere button niet meer de "active" class bezit, maar dat die word toegepast op de geklikte knop. Dit heb ik gemaakt als volgt:

<br>

<img width="1000" alt="image" src="https://github.com/Ryank2004/fix-the-flow-interactive-website/assets/25478764/c6f63aa8-c8ed-45b3-852e-e753f9b84078">

<br>

Ik selecteer eerst de ID waarbij ik een "AddEventListener" aan toevoeg met "click" <br>
Dit betekend eigenlijk "Wanneer er op de button word geklikt dan: ". <br>
Vervolgens zet ik een add en remove van de active class er onder.<br>
Dit doe ik precies het tegenovergestelde voor de ander knop.

## sections
