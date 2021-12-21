## **Szükséges Szoftverek**
>
> * RPi.GPIO modul
>
> * Python language
>
> * Flask Webserver
> 
> * PSUTIL modul
> 
> * Crontab setup
> 
> * water.py
>
> * auto_water.py
>
> * web_plants.py
>
> * main.html

## Működési Elv:

* Alapvetően Python kódot használunk ahhoz, hogy inicializáljuk és értelmezni tudjuk a szenzor által küldött értékeket.
* A rezisztív nedvesség szenzor által küldött jelek alapján döntjük el, hogy a talaj jelenleg nedves vagy száraz.
* Alapvetően "1"-es logikai értéket ad vissza a szenzor, ha nedves a talaj és "0" logikai értéket, ha száraz.  
* Különböző funkciókat írunk egy scripten belül.
* A szenzor értékének kiolvasását, Pumpa aktiválását, majd ".txt" file-ban tároljuk az utolsó "öntözés" dátumát és idejét.
* A Flask segítségével generálunk egy honlapot, ami távoli vezérlőként, nyomonkövetőként is funkcionál az öntöző számára.
* Illetve ehhez léterhozunk egy "auto-water" scriptet, ami mindezt ciklikusan és automatikusan el végzi.
* Végül Crontab segítségével megoldjuk, hogy a weboldal automatikusan elinduljon, ha bekapcsoljuk a Raspberry Pi-t.

## Megvalósítás

### Szoftverek, Modulok Telepítése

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

### Programok Megírása

* **water.py** 

A "water.py" egy Python script, ami a főbb funkciókat fogja ellátni a GPIO vezérlésben beleértve a szenzort, szivattyút.

**A python kód:**

Modulok Importálása:

`import RPi.GPIO as GPIO`
`import datetime`
`import time`

Funkció: 

`def get_last_watered()`

Visszaadja a .txt-ben tárolt értéket, amikor utoljára volt öntözve a növény.

`def get_status(pin = 8)`

Visszaadja a nedvesség szenzor logikai mért értékét '1' v. '0' (8-as GPIO PIN-en)

`def init_output(pin)`

A Kimeneti értékek inicializálása (megadott PIN-en).

`def auto_water(delay = 5, pump_pin = 7, water_sensor_pin = 8)`

Az "automata öntözés" fő funkciója. 
5 másodperces késleltetés, 7-es GPIO pin-en van a szivattyú, nedvesség szenzor a 8-as GPIO pin-en van.

Jelen formájában ellenőrzi a nedvességet:
- ha száraz, akkor aktiválja a pumpát, majd lementi .txt-ben az utolsó öntözés idejét.
- CTRL+C kombinációval megszakítható a script.

`def pump_on(pump_pin = 7, delay = 1)`

A szivattyú aktiválása. 7-es GPIO PIN-en, 1 sec bekapcsolási idővel. 

* **auto_water.py** 

A Flask Webserver-hez kötött script.
Gyakorlatilag aktiválhatóvá teszi a "water.py" script-ben található "auto_water()" funkciót.

`if __name__ == "__main__": # weblaphoz kötés`

`water.auto_water() # aktiválja az "auto_water" funkciót.`

* **web_plants.py**

Ez a script tartalmazza a "main.html"-hez kötött python scripteket.

`check_last_watered()`

Gomb nyomására lekéri a "last_watered" funkciót.

`action()`

Figyeli a sensor adatokat, átfordítja megadott szöveggé a szenzor "1" és "0" értékét a honlap számára.

`action2()`

Aktiválja a szivattyút.

`auto_water(toggle)`

Funkcionálisan aktiválja vagy megszakítja az "auto_water.py" scriptet.

* **main.html**

Egyszerű weboldal, könnyen vezérelhető "remote control" megoldásához.

`<body>`

`<h1>PLANT HELPLINE</h1>`

`<h2>The date and time on the server is: {{ time }}</h2>`

`<h2> {{ text }} </h2>`

`<a href="/auto/water/ON"><button>Turn ON Auto Watering</button></a>`

`<a href="/auto/water/OFF"><button>Turn OFF Auto Watering</button></a>`

`<a href="/sensor"><button>Check Soil Status</button></a> <br>`

`<a href="/water"><button>Water Once</button></a>`

`<a href="/last_watered"><button>Check Time Last Watered</button></a>`

`</body>`

Egyszerű honlap megoldása 5db "gomb"="button" vezérlővel.

* **Crontab létrehozása**

`crontab -e`

Megnyitja a crontab file-t szerkesztésre.

A legutolsó üres sorhoz kell hozzáadni az alábbi bejegyzést, majd lementeni a crontab-ot:

`@reboot cd <your path to web_plants>; sudo python3.4 web_plants.py`

Így a pi újrainduláskor automatán elindítja majd a Flask webservert.

