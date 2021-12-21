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







