# Werking van ngPost+

Deze handleiding hoort bij **ngPost+ 5.1.2 voor Windows x64**. De namen tussen haakjes zijn de Engelse benamingen die je kunt tegenkomen.

## Wat doet de app?

Je selecteert lokale bestanden of mappen. ngPost+ kan die comprimeren, optioneel PAR2-herstelbestanden toevoegen, via de door jou ingestelde Usenet-provider uploaden en een NZB-bestand schrijven.

**Bestanden kiezen → eventueel comprimeren/PAR2 maken → posten → NZB opslaan.**

Een NZB is een verwijzingsbestand naar de geposte artikelen; het bevat niet de oorspronkelijke bestanden zelf. PAR2 voegt herstelgegevens toe. Een archiefwachtwoord beveiligt een archief, maar geeft geen garantie op anonimiteit van een upload.

Je hebt zelf een Usenet-account nodig waarbij posten is toegestaan. De app levert geen providerabonnement en geen verspreidingsrechten op het materiaal.

## 1. Installeren of portable gebruiken

Download de gewenste uitvoering op de [releasepagina](https://github.com/Vladimir-TB/ngpost-/releases/tag/v5.1.2).

| Uitvoering | Gebruik |
|---|---|
| Installer | Voer de setup uit. De normale installatie bewaart de configuratie in je gebruikersprofiel. De setup biedt ook een portable modus. |
| Portable ZIP | Pak de volledige ZIP uit in een schrijfbare map en start `ngPost.exe`. De configuratie staat als `ngPost.conf` naast de app. |

De installer begint standaard in het Engels; Nederlands is selecteerbaar. De taal van de installer en de taalkeuze in de app zijn afzonderlijke instellingen. RAR, PAR2 en de benodigde Qt-bestanden worden meegeleverd. Laat de mappen en DLL-bestanden bij elkaar staan.

De app en installer zijn niet digitaal ondertekend. Wanneer een portable start klaagt over ontbrekende VCRUNTIME/MSVCP-bestanden, installeer je de meegeleverde `vc_redist.x64.exe`.

RAR is afzonderlijk gelicentieerd. De standaard RAR-voorwaarden bieden een proefperiode van 40 dagen; daarna is voor verder gebruik een passende licentie nodig, tenzij afzonderlijk anders overeengekomen. Zie `notices/RAR-EULA-en.html` in het pakket.

## 2. Je server instellen

Open **Instellingen → Servers** (Settings → Servers).

| Instelling | Wat vul je in? |
|---|---|
| Host | De upload-/nieuwsserver van je provider. |
| Port en SSL | De combinatie die je provider voorschrijft; vaak 563 met SSL of 119 zonder SSL. |
| Connections | Het aantal toegestane verbindingen. Overschrijd de limiet van je abonnement niet. |
| Username / Password | Je eigen accountgegevens. Deel deze niet in screenshots of openbare issues. |
| Aan/uit | Zorg dat de gewenste server ingeschakeld staat. |

## 3. Voorkeuren controleren

Open **Instellingen → Voorkeuren** (Preferences).

- **Poster:** de afzenderwaarde voor headers en NZB.
- **Groups:** de nieuwsgroepen waarnaar je wilt posten, gescheiden door komma's.
- **NZB path:** een schrijfbare map voor de NZB-uitvoer.
- **Threads / Retry / Article size:** uploadinstellingen; begin met de standaardwaarden en volg beperkingen van je provider.
- **Archive password:** een optioneel vast standaardwachtwoord. Controleer daarnaast de instelling per sessie als je een afwijkend wachtwoord gebruikt.
- **Themakleur:** kies een kleur; de hele lichte of donkere interface kleurt mee. **Reset** herstelt de standaardkleur. Scroll zo nodig naar de onderkant van de voorkeuren.

Bewaar een werkende configuratie met **Config opslaan** (Save Config).

## 4. Eén post maken

Gebruik **Snel posten / Quick Post**.

1. Kies bestanden met **Select Files**, of een map met **Select Folder**.
2. Zet compressie aan wanneer je een map wilt posten. Kies een schrijfbare tijdelijke compressiemap.
3. Open **Geavanceerd tonen** voor onder andere archiefnaam, wachtwoord, volume-instellingen en PAR2.
4. Controleer het NZB-pad en je overige instellingen.
5. Klik op **Post Files** en volg de voortgang en het log.
6. Controleer na afronden of de NZB is geschreven en of er fouten zijn gemeld.

De **Kopieer**-knoppen naast NZB-bestandsnaam, archiefnaam en wachtwoord staan bij de geavanceerde velden. Ze kopiëren de betreffende sessiewaarde. Ook na afronden blijven de juiste gegevens beschikbaar. Een NZB-naam wordt zonder het lokale mappad gekopieerd.

## 5. Meerdere sessies voorbereiden

Gebruik **Automatisch posten / Auto Posting** om bestanden of submappen in grotere aantallen te verwerken.

1. Stel de tijdelijke compressiemap in.
2. Kies de bronmap bij **Auto Dir**.
3. Klik op **Scan** en controleer de gevonden items. Verwijder ongewenste items uit de selectie.
4. Kies vooraf de gewenste opties voor namen, wachtwoorden, compressie en PAR2.
5. Gebruik **Generate Posts** om voor de gekozen items afzonderlijke sessies te maken. Bij grote aantallen zie je voortgang en kun je annuleren.
6. Controleer de sessies en klik op **Alle sessies starten** om de voorbereide sessies in tabvolgorde in de wachtrij te zetten.

Er draait één uploadjob tegelijk. Actieve, al ingeplande, lege en voltooide sessies worden niet nogmaals gestart. De bestaande optie om de volgende compressietaak alvast voor te bereiden blijft ondersteund.

Bij een bestaande NZB-bestandsnaam kun je **overslaan**, **overschrijven**, een **unieke naam** kiezen of de batch **annuleren**. Je kunt een keuze op alle conflicten toepassen. Overschrijven vervangt de bestaande NZB; kies een unieke naam als je die wilt bewaren.

## 6. Een map bewaken

**Monitor Folder** bewaakt een map op nieuwe bestanden. Controleer de bronmap en de ingestelde opties voordat je de bewaking start. Opties voor willekeurige namen/wachtwoorden, PAR2 en opruimen kunnen gelden voor de nieuwe jobs.

Zet **delete files once posted** alleen aan wanneer de bronbestanden na een geslaagde post daadwerkelijk verwijderd mogen worden. Begin met eigen testbestanden en controleer de uitkomst voordat je dit voor een grotere map gebruikt.

## 7. Bijwerken zonder instellingen te verliezen

- Sluit ngPost+ voordat je bijwerkt.
- **Normale installatie:** voer de nieuwe installer uit voor dezelfde Windows-gebruiker en de bestaande installatiemap. De vaste installatie-identiteit zorgt ervoor dat de bestaande installatie wordt bijgewerkt. Taal en configuratie blijven behouden.
- **Portable:** pak de volledige nieuwe ZIP uit over de bestaande portable map en behoud je `ngPost.conf`. De download bevat geen persoonlijke configuratie.
- De app heeft hiermee geen automatische achtergrond-updater gekregen; je start de update zelf.

## Veelvoorkomende vragen

| Probleem | Controle |
|---|---|
| Kan niet verbinden of posten | Host, poort, SSL, accountgegevens, uploadrechten en verbindingslimiet van je provider. |
| Geen archiver gevonden | Staat `rar.exe` nog naast `ngPost.exe` en is de volledige distributie uitgepakt? |
| Een map kan niet gepost worden | Staat compressie aan? |
| Geen NZB-bestand | Bestaat de doelmap en is deze schrijfbaar? Controleer ook het log en eventuele naamconflicten. |
| PAR2 werkt niet | Is `par2.exe` aanwezig en is de PAR2-optie correct ingesteld? |
| Kopieerknoppen ontbreken | Open **Geavanceerd tonen**. |
| Kleurkiezer niet zichtbaar | Open Voorkeuren en scroll naar Themakleur onderaan. |

Meer uitleg staat in **Help** in de app. Meld reproduceerbare fouten via [Issues](https://github.com/Vladimir-TB/ngpost-/issues), met versie, stappen en een geanonimiseerd log.

[Terug naar Home](Home) · [Laatste verbeteringen](Laatste-verbeteringen) · [Geschiedenis](Geschiedenis)
