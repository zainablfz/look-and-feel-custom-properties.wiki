# Benaming

In mijn CSS maak ik gebruik van de BEM benaming. Hiermee begin ik met een block, vervolgens met een element. 
Hieronder is een voorbeeldcode hoe ik in mijn huidige project de CSS heb gestructureerd. Hierin staat de styling van de header en het 'logo' van de Buurtcampus/ de Hallen. 

``` CSS
.header {
  min-height: 100vh;
  width: 100%;
  background-image: linear-gradient(rgba(4, 9, 30, 0.7), rgba(4, 9, 30, 0.7)),
    url(assets/amsterdamwest.jpg);
  background-position: center;
  background-size: cover;
  position: relative;
}
```
``` CSS
.header__branding {
  margin: 0.6em;
  font-size: 1.6em;
  font-weight: bold;
}
```

# Nesting


Uitleg


Code