# Aktuální stav

Současná stabilní verze (TLS Long Term Support): 2.18

Jinou verzi, než LTS nedoporučujeme.

# Charakteristika

QGIS http://qgis.org je samostatný desktopový program pro práci s geografickými daty. Pro svoje fungování nepotřebuje být připojen k žádné počítačové síti.

Pokud už ve vaší infrastruktuře existuje program ArcGIS od firmy Esri, QGIS má prakticky stejné nebo menší nároky na komunikaci po síti (nepotřebuje např. ověřovat svoji licenci).

# Instalace 

QGIS je multiplatformní software. Bez potíží jej nainstalujete na MS Windows, Linux ci Mac OSX. U MS Windows
existuji dvě možnosti: stáhnout kompletní balík jako "standalone" instalaci nebo pomocí pomocného programu network installer, viz [instalace v našich materiálech](http://training.gismentors.eu/qgis-zacatecnik/instalace/windows.html)

# Komunikace po síti

## Aktuálnost programu, zásuvné moduly

Při spuštění může komunikovat na portu 80 a 443 (HTTP a HTTPS) se vzdálenými servery a kontrolovat svoji aktuálnost a dostupnost případných nových verzí nainstalovaných zásuvných modulů. Toto chování při startu aplikace lze zakázat. 

## Datové zdroje

Plnohodnotně lze QGIS bez sítě využívat, ale vzhledem k charakteru práce konkrétního pracovníka se může stát, že nastane potřeba instalovat některý zásuvný modul nebo aby QGIS mohl stahovat data ze vzdálených serverů. 

Stahováním dat ze vzdálených serverů se rozumí stahování de-facto obrazových dat (PNG, JPG, TIFF) nebo stahování souborů XML. QGIS pro práci s těmito formáty využívá knihovnu GDAL (http://gdal.org), stejně jako celá řada projektů.

Další možností je připojní na portu (většinou) 5432 do databáze PostgreSQL a čtení dat přímo z databáze.

## Ukládání hesel
Hesla se ukládají v nezašifrované podobě do konfiguračního adresáře (`c:\users\uživatel\.qgis2\`). Používají se pouze pro přístup k některým vzdáleným serverům pro čtení dat z webových služeb a pro přístupy k databázi.

Při ukládání hesel QGIS varuje, že jsou uložena v nezabezpečené formě.

