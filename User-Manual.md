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

* **Python + RPi.GPIO modul telepítése**

1. Nyiss meg egy terminál ablakot és add ki az alábbi parancsot: `sudo apt-get update`

A parancs lényege:

Az apt egy "package manager", ami gyorsítja a hálózaton elérhető szoftveres frissítések idejét. 
Local cache segítségével tárolja, hogy milyen szoftveres csomagok, hol érhetőek el az interneten.
Az `apt-get update` parancs ezt a cache-ben található listát frissíti.

2. Ezután add ki az alábbi parancsot: `sudo apt-get upgrade`

Lényege:
Az “apt-get upgrade” frissíti az összes jelenleg a Rapsberry-n található csomagot a legfrisebb verzióra.

3. Végül add ki az alábbi parancsot: `sudo apt-get install python3-rpi.gpio`

Lényege:
Telepíti vagy frissíti a Python programozó környezetet, illetve a hozzá köthető Rpi.GPIO modult.


* **Flask + PSUTIL modul telepítése**
1. Add ki a következő parancsot: `$> python3.4 -m pip install flask `

Ez telepíteni fogja a "Flask Webserver"-t.

2. Majd add ki a következő parancsot: `$> python3.4 -m pip install psutil`

Ez telepíteni fogja a PSUTIL modult.

* **Mariadb**

1. Nyiss meg egy terminál ablakot és add ki az alábbi parancsot: `sudo apt-get update`

A parancs lényege:

Az apt egy "package manager", ami gyorsítja a hálózaton elérhető szoftveres frissítések idejét. 
Local cache segítségével tárolja, hogy milyen szoftveres csomagok, hol érhetőek el az interneten.
Az `apt-get update` parancs ezt a cache-ben található listát frissíti.

2. Ezután add ki az alábbi parancsot: `sudo apt-get install mariadb`

Lényege:
Ezzel a parnacssal letöltjüj a "Mariadb"(MySQL-t váltotta fel) csomagot a Pi-re.


3. Add ki az alábbi parancsot: `sudo mysql_secure_installation`

Lényege:
Biztonásgos módon telepíti a Mariadb-t.

4. Majd add ki az alábbi parancsot: `$ pip3 install mariadb`

Lényege:
Telepíti a Mariadb-hez tartozó "Python connector" modult.

5. Végül add ki ezt a parancsot: `sudo apt-get install mariadb-server mariadb-client php-mysql`

Lényege:
Telepíti a Mariadb-hez tartozó "PHP connector" modult.

* **[PHP(+mysqli)](https://www.php.net/manual/en/function.mysql-connect.php)**

1. Nyiss meg egy terminál ablakot és add ki az alábbi parancsot: `sudo apt-get update`

A parancs lényege:

Az apt egy "package manager", ami gyorsítja a hálózaton elérhető szoftveres frissítések idejét. 
Local cache segítségével tárolja, hogy milyen szoftveres csomagok, hol érhetőek el az interneten.
Az `apt-get update` parancs ezt a cache-ben található listát frissíti.

2. Ezután add ki az alábbi parancsot: `sudo apt-get install apache2 php libapache2-mod-php`

Lényege:
Ezzel a parancssal letöltjük a PHP környezetet Pi-re.

## Adatbázis Létrehozása

1. Lépj be az sql-be: `sudo mysql -u root -p`
2. Hozd létre az adatbázist: `CREATE DATABASE sensor;`
3. Válts az adatbázisra `USE sensor;`
4. Hozz létre admin felhasználót: `CREATE USER ‘admin’@’localhost’ IDENTIFIED BY ‘admin’;`
5. Add meg a jogosultságokat a felhasználónak: `GRANT ALL PRIVILEGES ON sensor.* TO ‘admin’@’localhost’;`
6. Mentsd el a módosításokat: `FLUSH PRIVILEGES;`
7. Indítsd újra a service-t: `sudo service mariadb restart`
8. Hozd létre a táblát: create table soil_Sensor(datetime BIGINT NOT NULL, wet BINARY NULL, wet_count INT NULL, last_watered VARCHAR(100) NULL);

## Programok, Scriptek aktiválása

* **water.py**
1. Töltsd le GIT-ről.
2. Másold be a `/Home/Pi/Public` mappába.

* **auto_water.py**
1. Töltsd le GIT-ről.
2. Másold be a `/Home/Pi/Public` mappába.

* **web_plants.py**
1. Töltsd le GIT-ről.
2. Másold be a `/Home/Pi/Public` mappába.

* **main.html**
1. Töltsd le GIT-ről.
2. Másold be a `/Home/Pi/Public/templates` mappába.
3. Szerkeszd a crontab-ot: `$> sudo crontab -e`
4. Add a végéhez ezt a sort: `@reboot cd <your path to web_plants>; sudo python3.4 web_plants.py`

* **check_wifi.sh**
1. Töltsd le GIT-ről.
2. Másold be a `/usr/local/bin` mappába.
3. Szerkeszd a crontab-ot: `$> sudo crontab -e`
4. Add a végéhez ezt a sort: `*/5**** /usr/bin/sudo -H /usr/local/bin/check_wifi.sh >> /dev/null 2>&1`

* **index.php**
1. Töltsd le GIT-ről.
2. Másold be a `/var/www/html` mappába.
3. Töröld a `/var/www/html` mappából az "index.html" file-t.

## Öntöző Rendszer Használata

1. Csatlakoztasd a szenzort a kívánt virágföldbe.
2. Ha nem aktiváltad az "index.php"-t, akkor automatikusan futnia kell a Flask servernek.
3. Nyiss böngészőt.
4. Add meg a 0.0.0.0 ip címet.
5. Kapcsold be az "auto_water" funkciót a gombbal.

Figyelem! - A rezisztív szenzor állandó használat alatt könnyen korrodálódik, így 3-4 hét alatt korrózió hatására veszthet a pontosságából.
