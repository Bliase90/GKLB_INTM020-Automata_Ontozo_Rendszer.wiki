# Hardware Tervezése I.

## Szükséges eszközök

## **Szükséges Eszközök**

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
>
> x db forrasztáshoz, átkötéshez vezeték [Link Nem Elérhető]
>
> 1db [Forrasztó állomás  vagy forrasztó páka](https://www.tme.eu/hu/details/zd-8936/forrasztoallomasok/solder-peak/?brutto=1&currency=HUF&gclid=Cj0KCQiAzfuNBhCGARIsAD1nu-_ZVF3PJP1aslpOpv1mBtR50LPO2CGGuKM38K7FnIKPUt6Sswdix6oaAqurEALw_wcB)
>
> 1 tekercs [Forrasztó ón](https://www.forrasztastechnologia.hu/forrasz-anyagok/forraszto-on) 
>
> 1db  kis méretű csillag csavarhúzó |[Link Nem Elérhető]

## Bekötési Rajz Vázlata

### Vázlat

![Bekötési Rajz Terv V1](https://i.imgur.com/Ci962xs.png)

### Áramköri Séma Vázlat
![Áramköri Séma Vázlata](https://i.imgur.com/D06wdIt.png)

### Raspberry GPIO számozás
![Raspberry GPIO számozás](https://www.jameco.com/jameco/workshop/circuitnotes/raspberry_pi_circuit_note_fig2.jpg)

### Szükséges Lépések Vázlatos Leírása

1. Létre kell hozni a **módosított 5V-os táp**ot. Ez azért szükséges, hogy az elektromotoros szivattyú külső forrsából kapja a tápot és ne a Raspberry Pi valamelyik 5V-os GPIO kimenetéről.
2. A táp pozitív lábát össze kell kötni a a szivattyú pozitív lábával.
3. Az **összekötött két pozitív lábat** be kell vezetni a relés panelbe (kiválasztott relé legalsó vonalához).
4. A **módosított táp földelését** csatlakoztatni kell a kiválasztott relé középső vonalára.
5. A **szivattyú fázisát** csatlakoztatni kell a kiválasztott relé legfelső vonalára. 
6. A **nedvesség szenzor földelését** csatlakoztatni kell a GPIO 14(GND)-os lábhoz.
7. A **nedvesség szenzor "jel vonalát"** csatlakoztatni kell a GPIO(GND) 14-es lábhoz.
8. A **nedvesség szenzor "pozitív vonalát"** csatlakoztatni kell a GPIO(5V) 02-es lábhoz.
9. **Raspberry Pi GPIO 04 lábát** össze kell kötni a relés panel "IN-1" lábával.
10. **Raspberry Pi GPIO 02 lábát** össze kell kötni a relés panel "VCC" lábával.
11. **Raspberry Pi GPIO 06 lábát** össze kell kötni a relés panel "GND" lábával.