Welcome to the WPFVS wiki!

Doku: Installation Scrapy
Benuzte Software:
	- Virtual Box
	- Debian latest (8.8)
	- Python Ver 3
	- pip
	- Virtual Environment
	- scrapy


Um auf einem lokalen System einen verteilten Cluster nachzubilden,
eignet sich Virtualbox in Verbindung mit Debian oder einem anderen Linux System.
Die Infrastruktur im Labor basiert zwar auf MacOSX Rechner, da das Projekt allerdings
in Python (einer Betriebssytem unabhängigen Sprache) entwickelt wird, kann man auch ein anderes OS für
die lokale Testumgebung verwenden.


Installation:
Für die Verwaltung der Virtuellen Maschinen wird VirtualBox verwendet.
Hierzu wird die für das Host Betriebssystem benötigte installation durchgeführt. https://www.virtualbox.org/manual/ch02.html

Im nächsten Schritt wir die aktuelle Version von Debian heruntergeladen. Hier kann die CD-ROM 1 Version verwendet werden

Nun da VirtaulBox installiert ist und die aktuellste Version des Debian Betriebsystems vorliegt, können die Virtuellen Maschinen angelegt werden:
um das labor nachzubilden benötigt es 3 VMs. Einen Verteiler und 2 Nodes. Sollte sich herausstellen, dass mehr Rechner benötigt werden. Können
später ohne Probleme noch weitere hinzugefügt werden.
Alle Rechner werden gleich aufgebaut und unterscheiden sich im nachhinein nur darin welche Teil des Verteilten Crawlers auf ihnen läuft.
(Die VMs können mit Standard Konfiguration eingerichtet werden)


Nach dem ersten Start des Systems

Wechsel in den Super User
	su

Den aktuellen Update Katalog ziehen und alle Upgrades installieren
	apt-get update
	apt-get upgrade

Prüfe ob Python3 instaiert ist:
	python3 -V

sollte der Befehl nicht die Versionsnummer zurückgeben muss Python3 noch installiert werden
	apt-get install -y python3

Jetzt muss noch pip Installiert werden(usage: pip3 install package_name) pip ist ein paketmanager, mit dem man Python Paket (z.B. scrapy ;) installieren kann)
	apt-get install -y python3-pip

Es wird allgemein Empfohlen auch die folgenden Pakete zu installieren, hab sie mir aber noch nicht im genauen angeschaut
	apt-get install build-essential libssl-dev libffi-dev python-dev

Im nächsten Schritt gilt es die Virtuelle Umgebung für Python zu installieren und einzurichten.
Mit Hilfe der Virtuellen Umgebung kann für jedes Python Projekt eine eigene Umgebung mit Variablen Paket und der gleichen angelegt werden,
sodass sollten 2 Projekte Python Pakete verwenden die nicht miteinander kompatibel sind diese dennoch in seperaten Umgebungen auf einem Rechne
laufen können.

venv installieren
	apt-get install -y python3-venv

AB HIER NICHT MEHR MIT DEM SUPER USER ARBEITEN!
	exit
  
Für ein neues Projekt einen neuen Ordner anlegen, in welchem alle(!) Projektbezogenen Dateien liegen
	mkdir project
	cd project

Virtuelle umgebung erstellen, wobei "project_env" der Name der Virtuellen Umgebung wird 
	python3 -m venv project_env

Als nächstes muss die neu angelegte Virtuelle Umgebung aktiviert werden (Das Konsolen Prefix ändert sich nach aktivierung)
	source project_env/bin/activate

Um die Umgebung wieder zu deaktivieren:
	deactivate



Nun können wir scrapy in unserer Umgebung installieren

Wenn noch nicht passiert jetzt die Virtuelle Umgebung installieren!
	source project_env/bin/activate

dann kann scrapy mit dem folgenen Befehl installiert werden (mit aktivierter venv kann der Befehl pip anstatt von pip3 verwedet werden)
	pip install scrapy

Sollte die Installation Fehlschlagen, kann es sein das pip noch ein update benötigt
	pip install --upgrade pip
	pip install scrapy

Nun haben wir eine lauffähige Python Entwicklungsumgebung für unser Projekt


