## Inleding

Op Woensdag 6 december was het zo ver, voor het eerst gingen we aan de slag met JS. 
De uitleg van Koop was duidelijk en begreep eigenlijk snel hoe het in elkaar zat.
Ik met deze pagina de focus op het bouwen met JavaScript leggen. De CSS conventions, properties en nesting kan je hier vinden: [CSS](https://github.com/Ryank2004/fix-the-flow-interactive-website/wiki/CSS-conventies,-properties-en-nesting)

Toen ik begon met bouwen heb ik de bestaande JavaScript verwijderd van de 2 buttons "aangeboden" en "gezocht".
Deze JavaScript had ik gegenereerd via ChatGpt. De bot gebruikte "if" en "if else". Koop vertelde mij dat dit erg onhandig is en dat je het korter kan schrijven met de manier waarop hij het had uitgelegd, die zie je hier op de foto.
<br>

**Uitleg Koop**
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

**HTML**
<br>
Ik heb voor beide knoppen verschillende sections gemaakt. Er zit nog geen echte content in.
Ze hebben beide een ID. Dit heb ik gedaan zodat de JavaScript ze kan onderscheiden van elkaar.
<br>
```html
<!-- overzicht van de kaarten wanneer "actief" actief is -->
        <section id="card-list-offered" class="card-list active">
            <div class="card">
                <img src="image1.jpg" alt="Image 1">
                <h3>Aangeboden</h3>
            </div>
            <div class="card">
                <img src="image2.jpg" alt="Image 2">
                <h3>Aangeboden 2</h3>
            </div>
         </section>
        
         <!-- overzicht van de kaarten wanneer "gezocht" actief is -->
        <section id="card-list-wanted" class="card-list">
            <div class="card">
                <img src="image1.jpg" alt="Image 1">
                <h3>Gezocht</h3>
            </div>
            <div class="card">
                <img src="image2.jpg" alt="Image 2">
                <h3>Gezocht 2</h3>
            </div>
         </section>
```
<br>
**CSS**
<br>

De CSS voor de section is ook nog erg standaard en is niet van toepassing op de micro interactie.
Ik gebruik dezelfde styling voor beide HTML sections. Ze hebben allebei dezelfde class (eentje met een extra active class). Alleen hebben ze dus een verschillende ID, zodat de JavaScript ze uit elkaar kan halen.
<br>

```CSS
.card-list {
    display: none;
    justify-content: space-around;
    flex-wrap: wrap;
  }
  
  .card-list.active {
    display: flex;
  }
  
  .card {
    width: 32em;
    margin: 1em;
    padding: 1.5em;
    box-shadow: 0 4px 8px 0 rgba(0,0,0,0.2);
    transition: 0.3s;

  & img  {
    width: 100%;
    height: auto; ;
    }

  & h3 {
        margin: 10px 0;
    }

}
  .card:hover {
    box-shadow: 0 8px 16px 0 rgba(0,0,0,0.3);
  }

```
<br>

**JavaScript**

<br>

De JavaScript om deze section te laten werken met de buttons is vrij simpel. Ik moet typen dat wanneer ik klik op een knop de active class word toegevoegd en bij de andere knop de active class verwijderd moet worden. <br>

'wantedBtn': Dit is een variabele die verwijst naar een HTML-element. Het is vergelijkbaar met de offeredBtn, maar in dit geval verwijst het naar een element dat de naam wantedBtn heeft.

<br>
'.classList': Dit refereert naar de lijst van classes die aan het wantedBtn element zijn toegekend.

<br>
'.add("active")': Deze methode wordt gebruikt om een nieuwe klasse toe te voegen aan het element. In dit geval wordt de klasse "active" toegevoegd.

<br>
'.remove("active")': Deze methode verwijdert een klasse van het element. Hier wordt de klasse "active" verwijderd van wantedBtn.
<br>

```JavaScript
/* gebruik getElementById als je class wilt selecterem, alleen elementen werken met queryselector*/
const offeredBtn = document.getElementById('offered');
const wantedBtn = document.getElementById('wanted');  /*niet vergeten een id bij je class te zetten in html*/
const offeredList = document.getElementById('card-list-offered');
const wantedList = document.getElementById('card-list-wanted');


offeredBtn.addEventListener('click', function() {
    offeredBtn.classList.add("active")
    wantedBtn.classList.remove("active")
    
    offeredList.classList.add('active')
    wantedList.classList.remove('active')
})

wantedBtn.addEventListener('click', function() {
    wantedBtn.classList.add("active")
    offeredBtn.classList.remove("active")
    
    offeredList.classList.remove('active')
    wantedList.classList.add('active')
})
```


