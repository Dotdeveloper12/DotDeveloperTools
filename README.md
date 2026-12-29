# Dot Developer Tools 0.2.1 en Dot Bridge

Lokale diagnose voor Android-beamers en andere Android-apparaten. De app kan instellingen opvragen, apparaatgegevens tonen, zichtbare apps doorzoeken en een rapport doorgeven aan een Windows-pc. Voor gebruik op een nieuw thuisnetwerk hoef je geen code te wijzigen. Geen root of ADB nodig.

## Downloads

- [Android-app downloaden](https://github.com/Dotdeveloper12/DotDeveloperTools/releases/latest/download/DotDeveloperTools.apk)
- [Dot Bridge voor Windows downloaden](https://github.com/Dotdeveloper12/DotDeveloperTools/releases/latest/download/DotBridge-Windows-0.2.zip)
- [Alle releases](https://github.com/Dotdeveloper12/DotDeveloperTools/releases)

## Installatie

1. Installeer DotDeveloperTools.apk op het Android-apparaat via de bestandsbeheerder. Gebruik bij een upgrade van versie 0.1 de optie Bijwerken. De aparte app Dot Cinema blijft ongewijzigd.
2. Pak DotBridge-Windows-0.2.zip uit en start DotBridge.exe op je Windows-pc. Het programma heeft geen Windows-uitgeverscertificaat. Controleer de herkomst en de meegeleverde broncode. Laat beveiligingsinstellingen actief.
3. Verbind beide toestellen met hetzelfde vertrouwde thuisnetwerk. De pc mag ook bekabeld aangesloten zijn. Open op Android het tabblad Dot Bridge. Typ het getoonde wifi-adres van de beamer op je pc en druk op Enter. Zie je geen adres, kijk dan in de wifi-instellingen van het toestel naar het IPv4-adres.
4. De pc toont het laptopadres en een tijdelijke code. Vul beide op Android in. Je hoeft nooit je wifiwachtwoord in te voeren.
5. Druk op de knop Pakketnamen als je de lijst van zichtbare apps wilt toevoegen. De verzendknop vermeldt of de lijst meegaat. Druk op Verzenden. De pc opent het rapport in Kladblok. Rapporten blijven lokaal bewaard in %LOCALAPPDATA%\DotCinema. Verwijder ze daar wanneer je ze niet meer nodig hebt.

## Netwerk en privacy

Dot Bridge kiest een lokale netwerkadapter waarvan het subnet overeenkomt met het apparaat. Ondersteund zijn privé-IPv4-adressen in 10.0.0.0/8, 172.16.0.0/12 en 192.168.0.0/16. Gastnetwerken, clientisolatie, een firewall of een VPN kunnen de verbinding blokkeren. Gebruik geen port forwarding. De ontvanger gebruikt TCP 8765, accepteert alleen het opgegeven bronadres en sluit na één rapport, tien aanvragen of circa vijf minuten. Sluit het venster om eerder te stoppen.

Het rapport bevat fabrikant, model, versie, build, menukoppelingen en eventueel pakketnamen. De overdracht en de code gaan onversleuteld over lokale HTTP. Alleen gebruiken op een vertrouwd netwerk. Het wifi-adres van de beamer wordt lokaal weergegeven. De app onthoudt het laatst ingevoerde pc-adres en de GitHub-repository op het toestel. Gegevens wissen verwijdert die voorkeuren. Pakketnamen delen staat standaard uit. Rapporten worden niet naar GitHub verstuurd.

## Updates

Open Updates en vul de openbare repository van de uitgever in als eigenaar/repository. Dotdeveloper12/DotDeveloperTools staat vanaf versie 0.2.1 al ingevuld. Zonder gepubliceerde release kun je handmatig via USB bijwerken. Voor een openbare release heeft de gebruiker zelf geen GitHub-account nodig.

1. Kies Laatste release ophalen. De app vraagt via Android DownloadManager de vaste HTTPS-link van GitHub Releases op. Hierbij maakt het apparaat contact met GitHub en de downloadservers van GitHub.
2. Blijf in de app, wacht tot de download klaar is en kies Controleren en Android-installatie openen. De app controleert pakketnaam, certificaat en versiecode. Bevestig zelf de installatie in Android. Als het proces voortijdig stopt, start de download opnieuw.
3. Alleen als je de uitgever vertrouwt kun je de app toestemming geven om deze installatie aan te vragen. Trek de toestemming nadien desgewenst weer in. De fabrikant kan dit scherm blokkeren. Gebruik dan de handmatige USB-route.

Android 8.1 (API 27) of hoger, werkende WebView, DownloadManager voor updates en Android-bestandskiezer voor export. Geëxporteerde basis-APK’s bevatten geen gebruikersgegevens of gesplitste modules. De fabrikant kan menu’s vervangen. Een beschikbare koppeling garandeert geen toegang. Deze app kan geen ADB inschakelen of firmware flashen. Nieuwere Android-versies kunnen de app-lijst beperken. De update vernieuwt alleen Dot Developer Tools, niet Dot Cinema, Dot Bridge of de beamerfirmware.

## Teststatus

Versie 0.2.1 is een testversie. De interface is getest met gesimuleerde rapporten in Chrome. De Windows-zelftest controleert adreskeuze, codes en rapportverwerking zonder echte netwerkverbinding. Een fysieke Android-test, echte netwerkoverdracht met 0.2 en download van een openbare GitHub-release zijn nog nodig.
