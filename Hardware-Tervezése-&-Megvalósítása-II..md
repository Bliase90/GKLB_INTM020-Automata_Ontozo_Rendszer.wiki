## **A Módosításhoz Szükséges Plusz Eszközök**

>
> 1db [sávraszteres próba panel](https://www.conrad.hu/p/kiserleti-nyakpanel-kemenypapir-90-x-50-x-16-mm-tru-components-1570117?gclid=Cj0KCQiA8ICOBhDmARIsAEGI6o3ic9pqtCfchmAHFby84jJXlYPNdULzfsHrLQxf0O0cwEem2QYpVlgaAnJXEALw_wcB)
>
> 1db [Potentiométer (10kOhm)](https://hu.farnell.com/tt-electronics-bi-technologies/p160kn-0qd15b10k/rotary-potentiometer-10kohm-16mm/dp/1782728?gclid=Cj0KCQiAzfuNBhCGARIsAD1nu--AaJTQH_BDBb4y6vAlDmec82BW9SiFY-LAyryHNM-SzqTraqJCZekaAlPdEALw_wcB&mckv=svgGb5eyG_dc|pcrid|513928396223|plid||kword||match||slid||product|1782728|pgrid|120785174877|ptaid|aud-910428655609:pla-327846201734|&CMP=KNC-GHU-GEN-SHOPPING-Whoop-14-April-2021&gross_price=true)
>
>![potméter](https://z9q5c2a5.stackpathcdn.com/wp-content/uploads/2018/03/10K-Potentiometer-datasheet.gif)
>
> 3db [LED (2db piros vagy sárga)](https://hu.farnell.com/multicomp-pro/mp008247/led-red-4mcd-629nm-5mm/dp/3796273?st=led%20diode) |[1db Zöld LED](https://hu.farnell.com/multicomp-pro/mp008248/led-green-2-5mcd-572nm-5mm/dp/3796274?st=led%20diode)
>
> 1db [Ellenállás (180 Ohm)](https://hu.farnell.com/multicomp/mf25-180r/res-180r-1-250mw-axial-metal-film/dp/9341420)
>
>![resistor](https://i.imgur.com/YxZvqof.png)
>
> 1db több érintkezővel rendelkező csatlakozó toldó 

>![toldó](https://malnapc.cdn.shoprenter.hu/custom/malnapc/image/cache/w640h480wt1q100/images/33214_A1112_Raspberry_Pi_GPIO_csatlakozo.jpg?>lastmod=1600705841.1629654137)

## Bekötési Rajz Vázlata

### Vázlat

![Bekötési Rajz Terv V2](https://i.imgur.com/za5suRa.png)

![Bekötési Rajz Terv V2](https://i.imgur.com/o804lew.png)


### Áramköri Séma Vázlat
![Áramköri Séma Vázlata](https://i.imgur.com/R34V21e.png)

### Raspberry GPIO számozás
![Raspberry GPIO számozás](https://www.jameco.com/jameco/workshop/circuitnotes/raspberry_pi_circuit_note_fig2.jpg)

### Szükséges Lépések Vázlatos Leírása

1. Sávraszteres Próba Panelt két kisebb darabra kell vágni.
2. Az "A." sávraszteres panel fogja tartalmazni a szivattyút és a hozzá tartozó LED-eket, ellenállást, illetve ez nyújta az összeköttetést a relés modulhoz. 
3. A "B." sávraszteres paneldarab fogja az összekötetést biztosítani a nedvesség szenzor és a raspberry között. Itt fogjuk elhelyezni a potentiométert is.
4. Forrassztással távolítsuk el a Raspberry Pi GPIO lábiról a kábeleket. 
5. Helyezzük a toldót a Pi GPIO PIN csatlakozójára.
6. Forrasszunk vissza a toldóraaz alábbi eddig is használt kábeleket:
* **Raspberry Pi GPIO 04 lábát** össze kell kötni a relés panel "IN-1" lábával.
* **Raspberry Pi GPIO 02 lábát** össze kell kötni a relés panel "VCC" lábával.
* **Raspberry Pi GPIO 06 lábát** össze kell kötni a relés panel "GND" lábával.
7. A **nedvesség szenzor "jel vonalát"** csatlakoztassuk a potentiométer "input" lábára.
8. A Potentiométer "output lábát kábellel forrasszuk a GPIO 14(PIN 8)-es lábhoz.
9. Az egyik Sárga/Piros LED pozitív lábát kössük a potentiometer "output" vonalára.
10. A **nedvesség szenzor "pozitív vonalát"** csatlakoztatni kell a GPIO(5V) 02-es lábhoz.
11. A **nedvesség szenzor "GND"** vonalát csatlakoztatni kell a potentiometer "GND" lábához.
12. A kiválasztott Sárga/Piros LED-nek (amelyik pozitív lába már a potentiometer "output"-ra van kötve) a negatív lábát kösse a potentiometer GND lábára.
13. Az egyesített GND csomópontot kösse a Raspberry Pi GPIO(GND) 14-es PIN-hez.
14. A módosított 5V-os szivattyú tápot csatlakoztassa egy csomópontba az alábbiakkal: szivattyú pozitív bemente, Zöld LED pozitív lába, 180Ohm-os ellenállás egyik lába.
15. 180 Ohm-os ellenállás másik lábát kösse össze a második Sárga/Piros LED pozitív lábával.
16. A második Sárga/Piros LED negatív lábát csatlakoztassa a kiválasztott relé legalsó vonalára.
17. A módosított 5V-os szivattyú táp földelését csatlakoztassa a kiválasztott relé középső vonalára.
18. A szivattyú fázisát, a Zöld LED negatív lábát csatlakoztassa egy csomópontba.
19. A 18. pontban kapott csomópontot csatlakoztassa az eddig már kiválasztott relé legfelső vonalára
