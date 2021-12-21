## Problémák Listája

**1.** Potentiometerrel való Kísérletezés. Először 20KOhm-os Potmétert használtam, de az teljesen bizonytalanná tette a szenzor logikai értékét.
> **Lehetséges megoldás:** Mivel a szenzor áramköri rajzából adódóan tudjuk, hogy 10KOhm-on működik, kipróbáljuk a 10KOhm-os potentiométert.
>

**2.** A Micro USB tápra kötött Sárga LED 2-3 napon belül kiégett
> **Lehetséges megoldás:** A LED értékének megfelelően kalkuláltunk az áramkörbe egy 180Ohm-os ellenállást, ami idealizálja a "LED"-en áthaladó áram >erősségét. 
>

**3.** A potentiometer-re kötött Sárga LED állandóan aktív (világít) és a szenzor ellenállás értékétől függő fényerővel teszi ezt.
> **Lehetséges megoldás:** A LED lába rossz helyre lett kötve, a pot méter "IN" lábára, ahol direkt bemeneti értékként kapja meg a szenzor által leadott > ellenállás értéket. Át kell kötni az "in" lábról az "out" lábra.
> 
**4.** Zöld LED nem aktív (nem világít).
> **Lehetséges megoldás:** A forrasztás kontaktos, javítani kellett.
> 
**5.** MySQL helyett Mariadb van. Emiatt telepítési parancsok nem működnek.
> **Lehetséges megoldás:** Utána kell olvasni az új parancsoknak.
> 
**6.** MySQL helyett Mariadb van. Emiatt Python parancsok nem működnek.
> **Lehetséges megoldás:** Utána kell olvasni az új szintaxisoknak.
> Link: [mariadb_python_guide](https://mariadb.com/resources/blog/how-to-connect-python-programs-to-mariadb/)
> 