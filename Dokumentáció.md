# Meteorológiai állomás - Raspberry pi-vel

## **Funkciók**
* Mérési időköz testre szabása
* Adatok mentése tetszőleges fájlba
* Adatok feltöltése mysql adatbázisba
* PHP control weblap
* Grafikon készítése
* Twitter postolás 
* E-mail küldése 

## **Követelmények**
* Python3 telepitve legyen *(3.7.1-en tesztelve)*
    - `sudo apt-get install python3.7.1`
* Raspberry pi *(Model 3 B+ tesztelve)*
* Sense HAT
* Mysql szerver *(Néhány funkció csak ennek segítségével érhető el)*
* PHP szerver *(A kezelő felület (index.php) csak akkor nyitható meg ha futtatunk egy webservert)*
* [Tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04)

## **Telepítési útmutató**
1. Tölsd le a repositorit zip-ben, majd csomagold ki /var/www/html/ mappába
2. Nyiss egy terminált és tallózd be a mappát ahova kicsomagoltad 
    * (`cd /var/www/html`)
3. Futtasd a weather.py-t (`python3 weather.py`)
**Fontos optimális müködés érdekében abba a mappába csomagold ki ami a leírásban van megadva**

## **Beállítások**
### Paraméterek
* **Mérési időközök beállítása:** paraméterrel `python3 weather.py -t [idő percben]`.
* **Adatok mentése saját fájlba saját helyre**: 
    * `python3 weather.py -o [/a/mappaahova/mented/fájl.kiterjesztés]`.
* **Tetszőleges dátumok közötti grafikon engedélyezése**:
    * `python3 weather.py -F "[kezdő dátum]" -T "[vég dátum]"`
    * Pl.:`python3 weather.py -F "2018-03-31 23:12:01" -T "2018-05-11 22:15:41"`

Alapértelmezetten az elindítástól óránként méri az adatokat és a weather.py mappájában létrehoz egy data mappát és abba egy év-hónap-nap.csv nevű fájlt hoz létre és ebbe menti az adatokat.
- Egyszerre mind kettő paramétert megadhatod pl.: `python3 weather.py -o /asd/mappa/adat.txt -t 10`
*természetesen [] jelek nélkül csak szimplán a kívánt értéket ird*

### Bizalmas adatok
A bizalmas adatok alatt a twitter api key-t, az email szerver beállításait, a mysql szerver adatait értem. A zip-ben van mindegyikre egy példa (twitter_auth.py, email_auth.py, mysql_auth.py) ezek önmagukba nem működőképesek. Ki kell tölteni a saját adataiddal. Persze csak azt amit használni akarsz. Pl.: Ha neked csak e-mail küldés kell akkor elég csak a email_auth.py-t kitülteni a kívánt adatokkal.

#### Twitter konfigurálása
* Itt mindössze 4 db kulcsra lesz szükséged amit a twittertől tudsz igényelni az alábbi [linken](https://apps.twitter.com). Ehhez szükséged van egy Twitter fiókra. 
* Az igénylés után értelemszerűen a megfeleő helyre bekell illeszteni a megfelelő kulcsot. 
* Ezek után a weather.py-ben a `#tw.post(date, temp, hum, pres)` sort módosísd erre: `tw.post(date, temp, hum, pres)` (töröld ki a # jelet).
* További konfigurációt a twitter_bot.py fájl módosításával tudsz. Pl.: A tweet szövegének módositása
* **Fontos!!! A twitter lehetőséghez bekell állítani a mysql-t is** (lásd lentebb)

#### Mysql konfigurálása
* Itt a mysql_auth.py fájlt kell kitölteni helyes adatokkal. Ehhez szükséges egy mysql szervert futtatnod. Erről tutorialt találsz [itt](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04).
* A beállított konfiguráció alapján kell kitölteni a mysql_auth.py fájl.
* Ezután márcsak a weather.py fájlban a `#mc.add_to_database(date, correct, hum, pres)` sort módosísd erre: `mc.add_to_database(date, correct, hum, pres)` (töröld ki a sor elejéről a # jelet)

#### E-mail konfigurálása
* Ehhez az email_auth.py fájlt kell kitölteni.
*Szükséged van egy smtp kiszolgálóra (Gmail: smtp.gmail.com:587)*
*Természetes szükséged van az adott szerveren egy fiókra (jelen esetben gmail fiókra)*
* Ezután nincs más dolgod csak a weather.py fájlban átírni a `#sendemail.send_email(sendemail.set_text(correct,date))` sort erre: `sendemail.send_email(sendemail.set_text(correct,date))` (töröld a sor elejéről a # jelet)
* További beállításokat a sendemail.py fájl módosításával tudsz elérni:
- `def send_email(msg,fromaddres="gaborka98@t-online.hu",toaddres="gaborka812@gmail.com",subject="Weather Station"):` sorban tudod módosítani a küldő címét - *fromaddres* (ide a sajátod ird), címzett címe - *toaddres*, tárgy - *Subject*.
- Az adott üzenetek szövegét ebben a fájlban fentebb találod. Alapból adott hőmérsékletek közt adott üzenetet küld de szabadon testre szabhatod azt kezdesz a kóddal amit szeretnél.

### Grafikon engedélyezése
* **Fontos!!! A grafikon engedélyezéséhez is elengedhetetlen a mysql beállítása** (lásd fentebb)
* A grafikon készítés engedélyezéséhez annyit kell csinálnod, hogy a weather.py-ben a `#plot.plot("all")` módosítod erre: `plot.plot("all")`
* További lehetőséget: 
    - Napi maxmimumok kimutatása `plot.plot("max")`
    - Napi minimumok kimutatása `plot.plot("min")`
    - Napi átlag hőmérsékletek kimutatása `plot.plot("avg")`
    - Grafikon tetszőleges dátumok közt  `plot.plot("custom","kezdő dátum", "vég dátum")`
    - **A dátum megadási formátuma: YYYY-MM-DD HH:mm:ss**
    - **A dátumok közti grafikonhoz ezeket a sorokat kell unkommentelned**:
        - `#if fromdate != None and todate != None:
        - #plot.plot("custom", fromdate, todate)`



Ezek elmentése külön külö fájlba törtnéik a megfelelő nevű .html fájlba (pl.: max.html, avg.html) melyek tartalmazzás az adott grafikont.

## Autómatizálás
- Terminál megnyitása
- Írd be `sudo nano ~/.bashrc`
- A fájl utolsó sora után írd be ezt: `python3 /var/www/html/weather.py`
- `Ctrl+x` majd `i` majd `Enter`
- Ezzel a rendszer betöltésével egyidejüleg betölti a python scriptet a megadott útvonalon.
