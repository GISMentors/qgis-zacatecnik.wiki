QGIS http://qgis.org je samostatný desktopový program pro práci s geografickými daty. Pro svoje fungování nepotřebuje být připojen k žádné počítačové síti.

Při spuštění může komunikovat na portu 80 a 443 (HTTP a HTTPS) se vzdálenými servery a kontrolovat svoji aktuálnost a dostupnost případných nových verzí nainstalovaných zásuvných modulů. Toto chování při startu aplikace lze zakázat.

Hesla se ukládají v textové podobě do konfiguračního adresáře (`c:\users\uživatel\.qgis2\`). Používají se pouze pro přístup k některým vzdáleným serverům pro čtení dat z webových služeb. V praxi jsou tyto servery většinou nezabezpečeny.

Plnohodnotně lze QGIS bez sítě využívat, ale vzhledem k charakteru práce konkrétního pracovníka se může stát, že nastane potřeba instalovat některý zásuvný modul nebo aby QGIS mohl stahovat data ze vzdálených serverů. 

Stahováním dat ze vzdálených serverů se rozumí stahování de-facto obrazových dat (PNG, JPG, TIFF) nebo stahování souborů XML. QGIS pro práci s těmito formáty využívá knihovnu GDAL (http://gdal.org), stejně jako celá řada projektů.

Pokud už ve vaší infrastruktuře existuje program ArcGIS od firmy Esri, QGIS má prakticky stejné nebo menší nároky na komunikaci po síti (nepotřebuje např. ověřovat svoji licenci).