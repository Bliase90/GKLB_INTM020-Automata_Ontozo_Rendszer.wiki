# Raspberry Előkészítés, Telepítések

## VNC aktiválása

1. SSH engedélyezése
* Hozz létre egy új text file-t: “New -> Text Document”.
* Módosítsd a nevét "ssh"-ra, ne legyen kiterjesztése a file-nak.
* Mozgasd a file-t a "root" mappába.
* Csatlakoztass a Pi-hez egy Ethernet kábelt.
* Putty-al lépj be SSH-n keresztül Pi-be.
* Add ki a rasp-config parancsot.
* Aktiváld a VNC funkciót
* Engedélyezd a hozzáférést.

2. VNC csatlakozás

* Futtasd a laptopra telepített VNC-t.
* Add meg a jelszót.
* Voalá.

## Hardware Összerakása

1. Létre kell hozni a **módosított 5V-os táp**ot. Ez azért szükséges, hogy az elektromotoros szivattyú külső forrsából kapja a tápot és ne a Raspberry Pi valamelyik 5V-os GPIO kimenetéről.
2. Sávraszteres Próba Panelt két kisebb darabra kell vágni.
3. Az "A." sávraszteres panel fogja tartalmazni a szivattyút és a hozzá tartozó LED-eket, ellenállást, illetve ez nyújta az összeköttetést a relés modulhoz. 
4. A "B." sávraszteres panel fogja az összekötetést biztosítani a nedvesség szenzor és a raspberry között. Itt fogjuk elhelyezni a potentiométert is.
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
19. A 18. pontban kapott csomópontot csatlakoztassa az eddig már kiválasztott relé legfelső vonalára.

## Szoftverek Frissítése


