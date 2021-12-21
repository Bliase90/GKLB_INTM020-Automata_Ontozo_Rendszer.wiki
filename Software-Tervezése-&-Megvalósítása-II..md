## **Módosításhoz Szükséges Szoftverek**
>
> * [mariadb (mysql server - raspberry pi)](https://mariadb.org/)
> * *  mariadb-python connector
> * *  mariadb php connector
>
> * Crontab setup
>
> * water.py
>
> * check_wifi.sh

## Működési Elv:

* Tovább fejlesztjük az öntöző rendszerünk.
* Létehozunk egy Pi-n futó lokális adatbázist, ami tárolni fogja az öntözéssel kapcsolatos adatokat.
* Ehhez telepítjük az SQL szervert és módosítjuk a "water.py" scriptet. 
* Ezen felül probléma, hogy a Raspberry Pi gyakran elveszti a Wifi kapcsolatot.
* Ehhez írunk egy check_wifi.sh "bash" scriptet.
* Ezt a scriptet hozzáadjuk Crontab-hoz is, hogy automatikusan fusson.


## Megvalósítás

### Szoftverek, Modulok Telepítése

* **mariadb**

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

### Programok Megírása

* **water.py** módosítása

A "water.py" egy Python script, ami a főbb funkciókat fogja ellátni a GPIO vezérlésben beleértve a szenzort, szivattyút.

**A python kód:**

Új Modulok Importálása:

`import os`
`import glob`
`import mariadb`
`import sys`

Új Funkciók: 

`conn = mariadb.connect(host="localhost", user="admin", password="admin", database="sensor")`

Definiálja za adatbázis kapcsolatot.

`cur = conn.cursor()`

Csatlakozik az adatbázishoz.

`sql = ("INSERT INTO soil_sensor (datetime,wet,water_count,Last_Watered) VALUES (%s,%s,%s,%s)", (secs, last_reading, consecutive_water_count, watered))`

Az "sql" változóba definiálunk "INSERT" query-t.

`cur.execute(*sql)`

`conn.commit()`

Aktiválja és commit-ot csinál a definiált query-n.

* **check_wifi.sh** 

`#!/bin/bash`

Jelzi, hogy ez "bash script".

`ping -c2 -i3 8.8.8.8;`

Megpróbálja ping-el elérni a 8.8.8.8 publikus DNS címet.

`sudo ip link set wlan0 down;`
`sudo ip link set wlan0 up;`

Ha nem sikerül újraindítja a wlan interface-t.

* **Crontab létrehozása**

`crontab -e`

Megnyitja a crontab file-t szerkesztésre.

A legutolsó üres sorhoz kell hozzáadni az alábbi bejegyzést, majd lementeni a crontab-ot:

`@reboot cd <your path to web_plants>; sudo python3.4 web_plants.py`

Így a pi újrainduláskor automatán elindítja majd a Flask webservert.

