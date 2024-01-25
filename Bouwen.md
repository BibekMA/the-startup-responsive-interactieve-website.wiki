# JS interactie 

## toelichting JS

Ik heb als interactie een hamburger menu gemaakt, ik was van plan om iets met scroll events te doen maar aangezien we niet heel veel tijd hadden heb ik het nog redelijk simpel gehouden, want scroll events vond ik nog net wat te uitdagend. De hamburger menu heb ik gemaakt volgens het drie stappenplan. Als heb ik de Qeury selectors alles geselecteerd. vervolgens de event listeners toegevoegd en als laatst daarmee de classist getoggled 

in mijn CSS zie je de active element dat ik had geselecteerd met JS

### JS interactie

```JS
const hamburger = document.querySelector(".hamburger");
const navMenu = document.querySelector(".nav-menu");

hamburger.addEventListener("click", () => {
  navMenu.classList.toggle("active");
});
```
```CSS
.nav-menu.active {
  left: 0;
  background: var(--blauw---);
  width: 100%;
  height: 13em;
  text-align: center;
  padding-top: 2em;
  color: white;
  list-style: none;
}
```

# semantisch HTML 

## toelichting semantisch HTML 

Ik ben nog niet zo goed met mooi semantisch html schrijven. In deze sprint was dat ook al best lastig omdat we niet heel veel tijd hadden voor de opdracht, waardoor ik een beetje gehaast, slordig html geschreven heb. Toch ik heb het als nog een beetje geprobeerd.

In de voorbeeld zie je dat ik een main heb met daarin in een section. In de section staat ook een h1 element, ik had begrepen dat sections eigenlijk alleen maar worden gebruikt als er een H element in zit, andere momenten wordt die niet gebruikt? In het voorbeeld zie je hoe ik het heb gedaan 

### voorbeelden semantisch HTML

```HTML
<main>

      <section class="landing-page">
        <h1>
          geïnteresseerd in website gemaakt door proffesionele webdevelopers en
          designers?
        </h1>
        <p>
          Wij zijn al jaren bezig met het ontwikkelen en designen van websites
          voor onze clienten, benieuwd naar hoe wij aan de slag gaan?<br />
          Heeft u al een lopende project, dan kunt u inloggen en uw voortgang
          controleren en bijhouden <br />
        </p>
        <div class="button-container">
          <a href="login.html">
            <button>Aanmelden</button>
          </a>
          <a class="bekijk-fases" href="login.html"
            >Inloggen
            <button>Inloggen</button>
          </a>
        </div>
      </section>

```

# CSS custom properties

## toelichting custom properties

Van onze opdracht gever hadden wij een huisstijl gekregen en daarin stonden ook de kleuren die werden gebruikt, die heb ik voordat ik begon met bouwen eigenlijk meteen in de root gezet. 

Ik had de custom properties niet gebruikt voor de font-size en family etcetera dus voor de volgende keer kan ik dat nu ook gaan doen.

```CSS
:root {
  /* colors for typography */
  --zwart---: #000;
  --wit---: #fff;
  /* secundary colors */
  --blauw---: #003cfb;
  --groen---: #02c758;
  --rood---: rgb(231, 70, 30);
  /* tertaire colors */
  --blauw-accenet--: #001863;
  --groen-accent--: rgb(0, 143, 63);
  --red-accent--: #670002;
  /* Fonts */
}
```

### voorbeelden custom properties 

```CSS
button:hover {
  background: var(--groen-accent--);
  color: var(--wit---);
  cursor: pointer;
}

.bekijk-fases {
  text-decoration: none;
  color: var(--wit---);
}

.onze-team div:nth-child(4) img:hover {
  box-shadow: 0 7px 14px var(--zwart---);
}


```






# Media Qeuries Tablet version

## toelichting Mediaqeuries

Ik heb de Nav een display block gegeven, dit is omdat ik eerder display none had gedaan, omdat ik een hamburger menu wilden hebben op mobile version. En door de block zie je hem nu wel weer.

De cards heb ik met Grid gedaan, de cards staan nu in tweetallen onder elkaar, zelfde heb ik gedaan met de footer.

```CSS
@media (min-width:640px){
nav ul{
   display: block;
   justify-content: center;
}
nav ul li{
   list-style: none;
}
nav li a{
   text-decoration: none;
   color: var(--wit---);
   margin: 1.0em 1.3em 0em 6em;
}
.cards{
   display: grid;
   grid-template-columns: 1fr 1fr;
}
.fase-one{
   width: 19em;
   height: 19em;
}
/* footer */
footer{
   display: grid;
   grid-template-columns: 1fr 1fr;
}
}
```

# Media qeuries dekstop version

## toelichting media qeuries

De cards staan nu in een 3/2 formatie onder elkaar i.p.v. in een 2/2/1 formatie. Ook de footer is wat anders, de footer columns staan nu allemaal naast elkaar

```CSS
* desktop versie */

@media (min-width:1080px){
   .cards{
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
   }
   /* footer */
   footer{
      display: grid;
      grid-template-columns: 1fr 1fr 1fr 1fr;
   }
}
``` 




