## Problémák Listája

**1.** A nedvesség szenzor túl érzékeny önmagában. Szinte lehetetlen megfelelően vezérelni ebben a formában a rendszert.
> **Lehetséges megoldás:** mivel a nedvesség szenzor rezisztív elven működik, így be lehetne építeni egy potentiometer-t, ami stabilizálná és >finomhangolhatóvá tenné a nedvesség szenzor által továbbadott logikai jelet.

**2.** A szenzor ellentétes jelet ad, mint amit a script érzékel.
> **Lehetséges megoldás:** A script első verziójában rosszul lett értelmezve a szenzor által érzékelt jel a "water.py" kódban.
>
> Nevezetesen:  `wet = get_status(pin = water_sensor_pin) == 0` 
>
> A 0-ás logikai érték a "száraz" és az 1-es érzékelt logikai érték a "nedves". 
>
> Tehát a megfelelő kód a `wet = get_status(pin = water_sensor_pin) == 1`

 