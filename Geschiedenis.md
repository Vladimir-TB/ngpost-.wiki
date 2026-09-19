# Geschiedenis van ngPost en ngPost+

## De oorspronkelijke ngPost

ngPost+ is gebaseerd op [ngPost van Matthieu (Max) Bruel](https://github.com/mbruel/ngPost), in de broncode genoemd als Matthieu Bruel. Het oorspronkelijke project is een Usenet-poster in C++/Qt met een opdrachtregel en grafische interface. De oorspronkelijke projectpagina biedt releases voor Linux, Windows en macOS.

De basis omvat het posten van bestanden, compressie, PAR2-herstelgegevens, NZB-uitvoer en automatisering. De GPL-licentie en oorspronkelijke makerscredits blijven onderdeel van deze fork.

## De ngPost+-fork

Deze repository heet **Vladimir-TB/ngpost-**; de app wordt gepresenteerd als **ngPost+**. De huidige distributie richt zich op Windows x64 met Qt 6. Dat is de scope van deze fork; de platformondersteuning van het oorspronkelijke project is geen belofte voor deze Windows-release.

De eerste commit in deze repository is van **28 maart 2026** en heet *Initial import (Qt6 port)*. Dit is de importdatum van deze repository, niet de ontstaansdatum van de oorspronkelijke ngPost.

## Van 5.1.0 naar 5.1.1

De [releasebeschrijving van 5.1.1](https://github.com/Vladimir-TB/ngpost-/releases/tag/V5.1.1) beschrijft 5.1.0 als de eerdere ngPost+-basis, met onder andere een licht/donkerthema, kleurkeuze en Windows-installer. Dat versienummer hoort bij deze fork, niet bij een upstreamrelease van dezelfde naam. In deze repository is daarvoor geen afzonderlijke publicatiedatum vastgesteld.

**5.1.1 verscheen op 28 maart 2026.** De gedocumenteerde verbeteringen waren vooral:

- Het onthouden van **Geavanceerd tonen** per scherm.
- Betere scheiding tussen een vast standaardwachtwoord en een wachtwoord per post.
- Correct opslaan en laden van providergegevens die met een `0` beginnen.
- Betrouwbaardere opslag van voorkeuren.
- Betere schaalbaarheid, met aandacht voor 123% en 150%.
- Een rustiger geavanceerd instellingenblok en meegeleverde PAR2-tool.

## 5.1.2 — 19 september 2026

Versie 5.1.2 herstelt de vindbaarheid van de kleurkiezer en laat de hele interface meeverkleuren. Grote mapbatches en de wachtrij zijn verbeterd, sessies kunnen gezamenlijk worden gestart en metadata kan met knoppen worden gekopieerd.

Ook de installer is aangepast: Engels als standaard, Nederlands als keuze en behoud van taal, map en portable modus bij bijwerken. Help bevat nu het wijzigingsoverzicht. Makerscredits, componentlicenties en de melding over verantwoordelijkheid voor uploads zijn aangevuld.

De publieke release bestaat uit een **installer** en een **portable ZIP**. Op verzoek zijn de extra gecombineerde broncodepakketten uit de downloadlijst verwijderd. De overeenkomstige broncode blijft via links en de release-tag beschikbaar. De app en installer zijn unsigned.

Lees het volledige overzicht bij [Laatste verbeteringen](Laatste-verbeteringen).

## Bronnen voor deze geschiedenis

- [Oorspronkelijke ngPost](https://github.com/mbruel/ngPost).
- [Eerste import in deze fork](https://github.com/Vladimir-TB/ngpost-/commit/d147a5e).
- [Gepubliceerde release 5.1.1](https://github.com/Vladimir-TB/ngpost-/releases/tag/V5.1.1).
- [Release 5.1.2](https://github.com/Vladimir-TB/ngpost-/releases/tag/v5.1.2) en [bijbehorende broncommit](https://github.com/Vladimir-TB/ngpost-/commit/13526fba751b4a02eb8f38b829cbf516005ba4ef).

[Terug naar Home](Home) · [Werking van de app](Werking-van-de-app)
