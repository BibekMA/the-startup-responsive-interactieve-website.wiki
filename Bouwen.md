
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

# Micro interactie 

Mijn micro interactie gaat een scroll down button worden. Zodra je op de button klikt ('zie onze werkwijze' button) Dan wordt je naar beneden gestuurd (met een scroll) waar alle fases staan.

## Wire-flow micro interaction

![20240115_103738](https://github.com/BibekMA/the-startup-responsive-interactieve-website/assets/144009662/699b2ca7-6640-490e-ba74-469f84566d30)


