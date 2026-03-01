**Kijk Centraal** is gebaseerd op de code van Jellyfin, dat betekend dat Jellyfin het fundament is waar Kijk op werkt. 

# Over de software

### Over Jellyfin
Jellyfin is een open source mediaserver waarmee u uw films en series zonder beperkingen kunt organiseren en afspelen.

### Wat is er anders?
Jellyfin is de basis voor het streamen van media. Dit hebben wij aangepast en toegevoegd voor een betere ervaring:

* Het Loket-systeem
* De Live TV zenders
* Betere homepagina
* Betere gebruikersinterface
* Een Probleem meldsysteem
* Snellere servercommunicatie tussen de instanties via ons eigen *cntrlcomm* protocol.
* Een makkelijk accountsysteem

# Achter de schermen
Op de cDC1 server staan heel wat services die Kijk Centraal draaiende houden. Hier zijn ze allemaal:

* Loket: Zorgt voor het aanvragen en automatiseren van content.
* Prowlarr: Zorgt dat content kan opgezocht worden op Torrentlocaties.
* Radarr: Beheert en download films.
* Sonarr: Beheert en download series.
* JFA-go: Beheert gebruikers.
* qBittorrent: Download bestanden naar de services die het aanvragen.
* Tracearr: Zorgt dat misbruik en malware geen plaatsvinden op het Kijk platform.
* Tunarr: Zorgt voor de TV-zenders en programmas.
