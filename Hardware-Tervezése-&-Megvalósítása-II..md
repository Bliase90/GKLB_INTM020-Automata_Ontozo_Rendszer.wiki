## **A Módosításhoz Szükséges Plusz Eszközök**

>
> 1db [sávraszteres próba panel](https://www.conrad.hu/p/kiserleti-nyakpanel-kemenypapir-90-x-50-x-16-mm-tru-components-1570117?gclid=Cj0KCQiA8ICOBhDmARIsAEGI6o3ic9pqtCfchmAHFby84jJXlYPNdULzfsHrLQxf0O0cwEem2QYpVlgaAnJXEALw_wcB)
>
> 1db [Potentiométer (10kOhm)](https://hu.farnell.com/tt-electronics-bi-technologies/p160kn-0qd15b10k/rotary-potentiometer-10kohm-16mm/dp/1782728?gclid=Cj0KCQiAzfuNBhCGARIsAD1nu--AaJTQH_BDBb4y6vAlDmec82BW9SiFY-LAyryHNM-SzqTraqJCZekaAlPdEALw_wcB&mckv=svgGb5eyG_dc|pcrid|513928396223|plid||kword||match||slid||product|1782728|pgrid|120785174877|ptaid|aud-910428655609:pla-327846201734|&CMP=KNC-GHU-GEN-SHOPPING-Whoop-14-April-2021&gross_price=true)
>
> 3db [LED (2db piros vagy sárga)](https://hu.farnell.com/multicomp-pro/mp008247/led-red-4mcd-629nm-5mm/dp/3796273?st=led%20diode) |[1db Zöld LED](https://hu.farnell.com/multicomp-pro/mp008248/led-green-2-5mcd-572nm-5mm/dp/3796274?st=led%20diode)
>
> 1db [Ellenállás (180 Ohm)](https://hu.farnell.com/multicomp/mf25-180r/res-180r-1-250mw-axial-metal-film/dp/9341420)
>
> 1db több érintkezővel rendelkező csatlakozó toldó 
>

## Bekötési Rajz Vázlata

### Vázlat

![Bekötési Rajz Terv V2](https://i.imgur.com/za5suRa.png)

![Bekötési Rajz Terv V2](https://i.imgur.com/o804lew.png)


### Áramköri Séma Vázlat
![Áramköri Séma Vázlata](https://i.imgur.com/R34V21e.png)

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