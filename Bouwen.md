
# Media Qeuries Tablet version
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