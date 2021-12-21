## **Módosításhoz Szükséges Szoftverek**

> *  mariadb php connector
>
> * [PHP(+mysqli)](https://www.php.net/manual/en/mysqli.quickstart.connections.php)
>
> * [High Charts (importálni kell php weboldalba)](https://api.highcharts.com/highcharts/time.timezone)
>
> * apache2 webserver (telepítve van Raspbian Image-en)
>
> * index.php

## Működési Elv:

* Tovább fejlesztjük az öntöző rendszerünk.
* A létehozott Pi-n futó lokális adatbázist, vizualizáljuk grafikonok segítségével.
* Ehhez telepítjük az php-t. 
* Létrehozunk egy index.php file-t, amit kezelni tud az Apache2 webserver.
* High Charts-al próbáljuk grafikonon megrajzolni a kinyert adatokat.


## Megvalósítás

### Szoftverek, Modulok Telepítése

* **[PHP(+mysqli)](https://www.php.net/manual/en/function.mysql-connect.php)**

1. Nyiss meg egy terminál ablakot és add ki az alábbi parancsot: `sudo apt-get update`

A parancs lényege:

Az apt egy "package manager", ami gyorsítja a hálózaton elérhető szoftveres frissítések idejét. 
Local cache segítségével tárolja, hogy milyen szoftveres csomagok, hol érhetőek el az interneten.
Az `apt-get update` parancs ezt a cache-ben található listát frissíti.

2. Ezután add ki az alábbi parancsot: `sudo apt-get install apache2 php libapache2-mod-php`

Lényege:
Ezzel a parancssal letöltjük a PHP környezetet Pi-re.

### Programok Megírása

* **index.php**

Az a file, mely wegoldalként megjeleníti az adatbázisból kinyert adatokat.

**PhP kód:**

`<?php`

`$username="admin";`
`$password="admin";`
`$database="sensor";`
`$localhost="localhost";`

`$mysqli = new mysqli($localhost, $username, $password, $database);`

Csatlakozás az sql szerverhez.

`$query = "SELECT datetime, water_count FROM soil_sensor";`

SQL Query definiálása. 

`$result = mysqli_query($mysqli, $query);`
`$dateTemp = array();`
`$index = 0;`
`while ($row = mysqli_fetch_array($result, MYSQL_NUM))`
`{`
`$dateTemp[$index]=$row;`
`$index++;`
`}`

SQL adatok lekérése és tárolása

`mysqli_close();`

`?>`

**High Charts kód:**

`$(function () {`

`$('#container').highcharts({`
`chart: {`
`type: 'line'`

Chart típusa (line).

`},`
`time: {`
`timezone: 'America/New_York'`

Időzóna beállítása.

`},`
`title: {`
`text: 'Watered vs Time'`
`},`
`xAxis: {`
`title: {`
`text: 'Time'`
`},`
`type: 'datetime',`
`},`
`yAxis: {`
`title: {`
`text: 'Watered_Count'`
`}`
`},`
`series: [{`
`name: 'Watered',`
`data: <?php echo json_encode($dateTemp, JSON_NUMERIC_CHECK);?>`

Használja a chart-hoz az adatbázisból visszakapott, "array"-ba tárolt értékeket.

`}]`
`});`
`});`