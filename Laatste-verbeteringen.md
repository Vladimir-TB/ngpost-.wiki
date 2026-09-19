# Laatste verbeteringen: ngPost+ 5.1.2

**Uitgebracht op 19 september 2026.** [Download installer of portable](https://github.com/Vladimir-TB/ngpost-/releases/tag/v5.1.2).

## Wat merk je als gebruiker?

| Verbetering | Waar en hoe? |
|---|---|
| De hele UI kleurt mee | Kies **Voorkeuren → Themakleur**. Achtergronden, panelen, velden, knoppen, menu's en dialoogvensters volgen de kleur, in licht en donker. Tekstcontrast wordt aangepast; fout- en postingstatussen houden hun betekenis. |
| Alle sessies starten | Gebruik de knop boven de werkruimte om voorbereide sessies in tabvolgorde te starten. Actieve, ingeplande of afgeronde sessies worden niet dubbel gestart. |
| Namen en wachtwoorden kopiëren | Open **Geavanceerd tonen**. Naast de NZB-bestandsnaam, archiefnaam en het wachtwoord staan kopieerknoppen. De juiste gegevens blijven na de post beschikbaar. |
| Grote mapbatches | Scannen en sessies genereren tonen voortgang en zijn te annuleren. De gekozen tab blijft staan en de interface blijft beter reageren. |
| Duidelijkere NZB-conflicten | Kies overslaan, overschrijven, unieke naam of annuleren. Dezelfde keuze kan op alle conflicten worden toegepast. |
| Uitleg in de app | Bovenaan **Help** staat **Nieuw in 5.1.2**, met verbeteringen, fixes en update-instructies in Nederlands en Engels. |

## Opgeloste problemen

- Minder blokkades tijdens mapverwerking en tussen jobs in de wachtrij.
- Dubbele initialisatie en dubbele sessies voorkomen.
- Betere afhandeling bij stoppen van uploadthreads en externe compressiehulpmiddelen.
- Een hulpmiddel dat niet kan starten beëindigt de job met een foutmelding; de job blijft niet eindeloos wachten.
- Een vastgelopen extern hulpmiddel kan worden beëindigd zonder de interface gedurende die afhandeling te blokkeren.
- Sessiewachtwoorden, expliciete wachtwoorden voor bestaande archieven en NZB-gegevens blijven correct beschikbaar.
- Een gereserveerde NZB-doelnaam wordt niet door een andere sessie in dezelfde batch gebruikt.

## Installer en portable

De installer start in het Engels en biedt Nederlands aan. Bij bijwerken worden de eerdere taal, installatiemap en portable modus onthouden. Een opgegeven portable doelmap wordt gerespecteerd. De configuratie blijft behouden; de portable ZIP bevat geen persoonlijke instellingen.

Beide downloads bevatten dezelfde executable. De oorspronkelijke installatie-identiteit is behouden voor updates over een bestaande installatie. Sluit de app vóór het installeren of uitpakken en behoud bij portable gebruik je `ngPost.conf`.

## Credits, licenties en verantwoordelijkheid

De oorspronkelijke makerscredits zijn hersteld. Componentlicenties zijn toegevoegd en de overeenkomstige broncode is via de releasepagina beschikbaar. Boven de werkruimte staat dat je verantwoordelijk bent voor je uploads en verspreidingsrechten moet hebben. De app garandeert geen anonimiteit.

**App en installer zijn niet digitaal ondertekend.** De checksums staan in de releasebeschrijving. De twee automatische GitHub-links *Source code (zip/tar.gz)* worden door GitHub zelf toegevoegd.

## Wat is gecontroleerd?

- Acht kleuren in licht en donker, kiezen/annuleren/reset, opslaan en herstart.
- Nederlandse en Engelse Help-pagina's.
- Mapbatches van 10, 100 en 500 items, inclusief annuleren en behoud van de geselecteerde tab.
- Wachtrijen van 5 en 100 sessies tegen een lokale NNTP-testserver, met beide instellingen voor het vooraf voorbereiden van compressie.
- Kopieerwaarden, wachtwoorden, NZB-conflicten, stop/herstart en externe hulpmiddelen.
- Geïsoleerde installer-/portable-upgrades, configuratiebehoud en identieke pakketpayload.

De test met 500 mappen duurde op de ontwikkelmachine circa 25 seconden; de grootste gemeten GUI-pauze was 82 ms. Dat is een lokale meting, geen prestatiegarantie voor andere computers of netwerkschijven. Er is niet getest met een echte Usenet-provider of een volledig schone Windows-installatie.

## Aanleiding

Deze versie behandelt gebruikersvragen over [de installertaal (#1)](https://github.com/Vladimir-TB/ngpost-/issues/1), [grote mapbatches en vastlopers (#2)](https://github.com/Vladimir-TB/ngpost-/issues/2) en [kopiëren en sessies starten (#3)](https://github.com/Vladimir-TB/ngpost-/issues/3).

[Terug naar Home](Home) · [Werking van de app](Werking-van-de-app) · [Geschiedenis](Geschiedenis)
