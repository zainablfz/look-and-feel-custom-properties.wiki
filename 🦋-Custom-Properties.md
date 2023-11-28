# 🎨 Color

In het project van de opdrachtgever waarin ik werk in een bestaande huisstijl volgens de living styleguide, maak ik gebruik van custom properties. In de ``:root`` gebruik ik dit voor kleurcodes, hiermee kan ik de kleuren (waarden) een naam geven en gebruiken als variabel in mijn CSS bestand. Ik heb ervoor gekozen om de drie meest voorkomende kleuren een naam te geven (primaryColor, secundaryColor & tertiaryColor) en de kleuren die vrijwel altijd hetzelfde blijven de naam van de kleur zelf te geven, zoals zwart en wit. 

``` CSS
:root {
--primaryColor: #46aa64;
--secundaryColor: #0a3250;
--tertiaryColor: #d4e9db;
--grey: #dfe4e5;
--black: #000000
 --white: #ffffff;
}
```

Ook is er in de huisstijl vastgelegd om in verband met toegankelijkheid een media query vast te leggen met `prefers-contrast: more`, zodat er indien nodig een duidelijker contrast ontstaat.

```CSS
@media (prefers-contrast: more) {
  :root {
    --green: #135c29;
  }
}
```


# 🔠 Font

Ik heb ook een font property gebruikt om vrijwel alle properties van de font die vaak voorkomen aan te duiden in 1 line code (shorthand).

 ```CSS
font: normal normal normal 16px/1.5 "AvantGardeGothicMedium";`
```