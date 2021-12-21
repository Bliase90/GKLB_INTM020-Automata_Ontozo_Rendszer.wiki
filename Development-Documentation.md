# **Fejlesztési Dokumentáció**

## **Bevezetés**
A projekt témája egy automata öntöző rendszer létrehozása Raspberry Pi segítségével.
A rövid elképzelés, hogy talaj nedvesség mérő szenzorral figyeljük a virágföldet.
Amikor az érték kirtikus, vagyis "száraz" értéket vesz fel, akkor a rendszer bekapcsol és meglocsolja a növényt.
Időt nyerve ezzel a növény tulajdonos számára a hétköznapokban.
Illetve, ha valaki feldékeny, akkor ez megoldja a problémát.

Vágjunk is bele a tervezésbe és megvalósításba...

## **Szükséges Eszközök**
> 1db [sávraszteres próba panel](https://www.conrad.hu/p/kiserleti-nyakpanel-kemenypapir-90-x-50-x-16-mm-tru-components-1570117?gclid=Cj0KCQiA8ICOBhDmARIsAEGI6o3ic9pqtCfchmAHFby84jJXlYPNdULzfsHrLQxf0O0cwEem2QYpVlgaAnJXEALw_wcB)
>
> 1db [Raspberry Pi 3 B+](https://www.amazon.de/-/en/Raspberry-1373331-Model-Motherboard-1GB/dp/B07BFH96M3/ref=sr_1_2?crid=MX10MM81RM3H&keywords=raspberry+pi+3b%2B&qid=1639915724&sprefix=raspberry+pi+3b%2B%2Caps%2C154&sr=8-2)
>
> 1db [4 vonallal rendelkező Relés Panel](https://www.amazon.co.uk/dp/B0057OC5O8/ref=as_at?slotNum=3&ie=UTF8&linkCode=gs2&linkId=79128c0fb9efa41048a1490b5007a164&imprToken=8aetm8z5QJ4fvAjzwZJJ0g&creativeASIN=B0057OC5O8&tag=thecybome-21&creative=9325&camp=1789)
>
> 1db [5V Elektro motoros kis méretű búvár szivattyú](https://www.amazon.co.uk/dp/B075JHL9CC/ref=as_at?slotNum=4&ie=UTF8&linkCode=gs4&linkId=bbb6764dfd57c0775e909dbad50ba711&imprToken=8aetm8z5QJ4fvAjzwZJJ0g&creativeASIN=B01LWQCXEL&tag=thecybome-21&creative=9325&camp=1789) 
>
> 1db [SparkFun Soil Moisture Sensor (nedvesség érzékelő szenzor)](https://www.sparkfun.com/products/13637)
>
> 1db [megfelelő hosszuságú flexibilis cső](https://www.invitalpet.hu/egyeb-osszekoto-elemek-csovek/invital-nagynyomasu-tomlo-10-meter?gclid=Cj0KCQiAzfuNBhCGARIsAD1nu-8OYM1Z07GT0zlfZfbim2RMiIW-HyBwdpWlgQM-I3xOAeZMvGaMxj0aAldlEALw_wcB)
>
> 1db [módosított külső 5V-os táp](https://tok-shop.hu/Halozati-tolto-adapter-5V-2000-mAh-USB-aljzat-microUSB-kabellel-Forever-feher-TC-01?gclid=Cj0KCQiAzfuNBhCGARIsAD1nu-9Ao94l3MWwPny78SevyivQl2zEzVdAjxRE2uBA29dB63XQ9SVi310aAhCAEALw_wcB)
>
> 1db [Potentiométer (10kOhm)](https://hu.farnell.com/tt-electronics-bi-technologies/p160kn-0qd15b10k/rotary-potentiometer-10kohm-16mm/dp/1782728?gclid=Cj0KCQiAzfuNBhCGARIsAD1nu--AaJTQH_BDBb4y6vAlDmec82BW9SiFY-LAyryHNM-SzqTraqJCZekaAlPdEALw_wcB&mckv=svgGb5eyG_dc|pcrid|513928396223|plid||kword||match||slid||product|1782728|pgrid|120785174877|ptaid|aud-910428655609:pla-327846201734|&CMP=KNC-GHU-GEN-SHOPPING-Whoop-14-April-2021&gross_price=true)
> 
> 3db [LED (2db piros vagy sárga)](https://hu.farnell.com/multicomp-pro/mp008247/led-red-4mcd-629nm-5mm/dp/3796273?st=led%20diode) |[1db Zöld](https://hu.farnell.com/multicomp-pro/mp008248/led-green-2-5mcd-572nm-5mm/dp/3796274?st=led%20diode)
>
> 1db [Ellenállás (180 Ohm)](https://hu.farnell.com/multicomp/mf25-180r/res-180r-1-250mw-axial-metal-film/dp/9341420)
>
> x db forrasztáshoz, átkötéshez vezetékek [Link Nem Elérhető]
>
> 1db [Forrasztó állomás  vagy forrasztó páka](https://www.tme.eu/hu/details/zd-8936/forrasztoallomasok/solder-peak/?brutto=1&currency=HUF&gclid=Cj0KCQiAzfuNBhCGARIsAD1nu-_ZVF3PJP1aslpOpv1mBtR50LPO2CGGuKM38K7FnIKPUt6Sswdix6oaAqurEALw_wcB)
>
> 1 tekercs [Forrasztó ón](https://www.forrasztastechnologia.hu/forrasz-anyagok/forraszto-on) 
>
> 1db  kis méretű csillag csavarhúzó |[Link Nem Elérhető]

Főbb eszközök Specifikációját lásd: ["Appendix_A: Required Equipment Details"](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Eszk%C3%B6z-Specifik%C3%A1ci%C3%B3k)szekcióban.
 
## **Szükséges Szoftverek**
>
> * [mariadb (mysql server - raspberry pi)](https://mariadb.org/)
> * *  mariadb-python connector
> * *  mariadb php connector
>
> * apache2 webserver (telepítve van Raspbian Image-en)
>
>* [Python (telepítve van, de frissíteni kell)](https://www.python.org/)
>
>* [PHP(+mysqli)](https://www.php.net/manual/en/function.mysql-connect.php)
>
>* FLASK (raspberry parancssorból telepíthető) 
>
>* [High Charts (importálni kell php weboldalba)](https://api.highcharts.com/highcharts/time.timezone)

## Fejlesztési Fázisok

### [Hardware Tervezése I.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Hardware-Tervez%C3%A9se-I.)

Tömören a Szekció Tartalma:
- Az első verzió hardware-es megtervezése.
- Szükséges Eszközök Beszerzése

### [Hardware Megvalósítása I.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Hardware-Megval%C3%B3s%C3%ADt%C3%A1sa-I.)

Tömören a Szekció Tartalma:
- Az első verzió hardware-es megvalósítása.
- Esetleges további lehetőségek elemzése.

### [Software Tervezése I.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Software-Tervez%C3%A9se-I.)

Tömören a Szekció Tartalma:

- Az első verzió software-es megtervezése.
- Esetleges fejlesztési lehetőségek felmérése.

### [Software Megvalósítása I.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Software-Megval%C3%B3s%C3%ADt%C3%A1sa-I.)

Tömören a Szekció Tartalma:
- Az első verzióhoz szükséges szoftverek telepítése.
- A tervezett kódok megírása.
- A Tervezett kódok kipróbálása.

### [Felmerülő Problémák I.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Felmer%C3%BCl%C5%91-Probl%C3%A9m%C3%A1k-I.)

Tömören a Szekció Tartalma:
- Felmerült problémák leírása.
- Felmerült problémák megoldásának módja. 

### [Hardware Tervezése II.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Hardware-Tervez%C3%A9se-II.)

Tömören a Szekció Tartalma:
- A második verzió hardware-es megtervezése.
- Szükséges Eszközök Beszerzése

### [Hardware Megvalósítása II.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Hardware-Megval%C3%B3s%C3%ADt%C3%A1sa-II.)

Tömören a Szekció Tartalma:
- A második verzió hardware-es megvalósítása.
- Esetleges további lehetőségek elemzése.

### [Software Tervezése II.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Software-Tervez%C3%A9se-II.)

Tömören a Szekció Tartalma:

- A második verzió software-es megtervezése.
- Esetleges fejlesztési lehetőségek felmérése.

### [Software Megvalósítása II.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Software-Megval%C3%B3s%C3%ADt%C3%A1sa-II.)

Tömören a Szekció Tartalma:
- A második verzióhoz szükséges szoftverek telepítése.
- A tervezett kódok megírása.
- A Tervezett kódok kipróbálása.

### [Felmerülő Problémák II.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Felmer%C3%BCl%C5%91-Probl%C3%A9m%C3%A1k-II.)

Tömören a Szekció Tartalma:
- Felmerült problémák leírása.
- Felmerült problémák megoldásának módja. 

### [Hardware Tervezése III.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Hardware-Tervez%C3%A9se-III.)

Tömören a Szekció Tartalma:
- A harmadik verzió hardware-es megtervezése.
- Szükséges Eszközök Beszerzése

### [Hardware Megvalósítása III.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Hardware-Megval%C3%B3s%C3%ADt%C3%A1sa-III.)

Tömören a Szekció Tartalma:
- A harmadik verzió hardware-es megvalósítása.
- Esetleges további lehetőségek elemzése.

### [Software Tervezése III.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Software-Tervez%C3%A9se-III.)

Tömören a Szekció Tartalma:

- A harmadik verzió software-es megtervezése.
- Esetleges fejlesztési lehetőségek felmérése.

### [Software Megvalósítása III.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Software-Megval%C3%B3s%C3%ADt%C3%A1sa-III.)

Tömören a Szekció Tartalma:
- A harmadik verzióhoz szükséges szoftverek telepítése.
- A tervezett kódok megírása.
- A Tervezett kódok kipróbálása.

### [Felmerülő Problémák III.](https://github.com/Bliase90/GKLB_INTM020-Automata_Ontozo_Rendszer/wiki/Felmer%C3%BCl%C5%91-Probl%C3%A9m%C3%A1k-III.)

Tömören a Szekció Tartalma:
- Felmerült problémák leírása.
- Felmerült problémák megoldásának módja. 