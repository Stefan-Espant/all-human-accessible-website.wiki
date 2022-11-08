## Analyseren

Na de eerste sprint review ben ik begonnen met onderzoeken hoe ik meer functionaliteiten kon toevoegen.
Sprint drie zal ook gekenmerkt worden door het veelvoudig bouwen en testen op toegankelijkheid volgens de WCAG richtlijnen. Ik heb in deze sprint de volgende zeven user stories uit weten te voeren. 

* [Als vervoersregio wil ik feedback kunnen ontvangen (via mail) op de ervaring en inhoud van de website](https://github.com/fdnd-agency/vervoerregio-amsterdam/issues/14)
* [Als bezoeker van de tool wil ik contactinformatie kunnen achterhalen over wie de eigenaar/maker van deze tool is](https://github.com/fdnd-agency/vervoerregio-amsterdam/issues/15)
* [Als organisatie wil ik feedback kunnen geven op de tool, zodat de tool zonnodig verbeterd kan worden](https://github.com/fdnd-agency/vervoerregio-amsterdam/issues/6)
* [Als organisatie wil ik weten waar ik terecht kan bij vragen, zodat ik meer duidelijkheid kan krijgen over toegankelijkheidsverbeteringen](https://github.com/fdnd-agency/vervoerregio-amsterdam/issues/5)
* [Lettertype groter/kleiner button?](https://github.com/orgs/fdnd-agency/projects/8/views/1#)
* [Contrast button?](https://github.com/orgs/fdnd-agency/projects/8/views/1#)
* [Als bezoeker zou ik de tool willen delen op social media](https://github.com/fdnd-agency/vervoerregio-amsterdam/issues/16)

## Ontwerpen

De schetsen die ik heb neergezet deze sprint waren nihil. 
Uit de vorige sprint kwam al goed naar voren welke knoppen er toegevoegd zouden worden en dat ze deze sprint in het product verwerkt werden.

[Ga naar de schetsen](https://github.com/Stefan-Espant/the-client-case/wiki/Index#ontwerpen)

## Bouwen

### HTML

Voor de bouw van een sectie waarin feedback gegeven kon worden, gaf de opdrachtgever al aan dat de gebruiker zou kunnen kiezen uit een aanal emoties. Zo maakte ik drie knoppen voor een vrolijk, neutraal en ongelukkige reactie op de tool. Omdat mensen intuïtieve wezens zijn past deze wijze van antwoorden beter dan met een keuze uit ja en nee.<br><br>
<img width="480" alt="Schermafbeelding 2022-11-08 om 12 08 57" src="https://user-images.githubusercontent.com/89298385/200549622-333d6b16-0f42-41c6-81aa-ad007623343d.png">

Deze sectie bevat de tweede helft van de footer met vier functies. De bovenste twee links bevat een functie om direct Vervoerregio Amsterdam te contacten via e-mail. De tweede link verwijst de gebruiker door naar een pagina over de ontwikkelaar van de tool. 

De laatste sectie beschikt over de functie om Toolgankeijk te delen op social media. Er staan twee knoppen voor zowel Facebook als Twitter waarop het gedeeld kan worden. Op deze platformen is de Vervoerregio Amsterdam tevens actief.
<br><br>
<img width="480" alt="Schermafbeelding 2022-11-08 om 12 09 43" src="https://user-images.githubusercontent.com/89298385/200549630-1b45a67d-4f05-4b75-bcbe-ecefab5d10d1.png">

Op de laatste afbeelding is de broncode te zien van de ui-settings, oftewel het menu om de stijl van de pagina te manipuleren om toegankelijker te worden. De eerste link verwijst de gebruiker terug naar de homepage. De twee knoppen daaronder hebben de functie om alle tekst in het folder element te vergroten tot tweehonderd procent. De andere knop toggled een kleur instelling waardoor alle kleuren op de pagina het contrast laten vergroten zodat de verhouding goed genoeg is om te voldoen aan het AAA-niveau van de WCAG richtlijnen. De opdrachtgever gaf aan dat dubbel AA voldoende was, ik ging daar niet akkoord mee en was ervan overtuigd dat triple A haalbaar was.
<br><br>
<img width="480" alt="Schermafbeelding 2022-11-08 om 12 10 31" src="https://user-images.githubusercontent.com/89298385/200549634-661d307e-b7a7-4c96-9e11-f1626c032fb9.png">

### CSS

In CSS heb ik een aantal default instellingen voor `kleur` en `font-size` aangemaakt voor de sectie `ui-settings`. 

<img width="240" alt="Schermafbeelding 2022-11-08 om 13 47 56" src="https://user-images.githubusercontent.com/89298385/200571751-2a2b7f98-2e5a-4ca9-9532-53f081c0bcd7.png">
<img width="240" alt="Schermafbeelding 2022-11-08 om 13 48 04" src="https://user-images.githubusercontent.com/89298385/200571752-492ee43d-90e8-4275-904e-32bc9df4a230.png">

Zodra de gebruiker op een specifieke knop klikt, voegt javascript deze class toe in de `body` tag.

<img width="240" alt="Schermafbeelding 2022-11-08 om 13 47 43" src="https://user-images.githubusercontent.com/89298385/200572626-5067e7a5-b7d2-4b1c-a38f-3918d5cdefa4.png">

### Javascript

Zo ziet het systeem eruit in javascript van de verschillende functies.<br>
In de onderstaande code wordt de functie alsvolgt uitgevoerd. Het id met de naam `fontIncrease` word in het document opgezocht. Hieraan word de functie `fontSize()` uitgevoerd. In Javascript bevindt zich een array die wisselt tussen de honderd en tweehonderd procent.

<img width="640" alt="Schermafbeelding 2022-11-08 om 13 52 40" src="https://user-images.githubusercontent.com/89298385/200572997-d18bac50-a7bb-4704-a0a6-daede1b40005.png"><br>

In deze code die het kleur contrast vergroot werkt het net even anders. De overeenkomst is hetzelfde dat de variabel `contrastTrigger` de `.contrast-trigger` op zoekt, maar in plaats van wisselen in javascript voegt hij in de `html` de class `.dark-contrast` toe in de `body`.

<img width="440" alt="Schermafbeelding 2022-11-08 om 13 53 34" src="https://user-images.githubusercontent.com/89298385/200573001-80e8df84-d5f3-4f1f-b895-e187e132c924.png"><br>

Tot slot had ik nog een functie toe te lichten. Dat was de functie van de feedback sectie. Ook hier weer zoekt javascript de `id` #emotion-group op en vervangt de inhoud met de inhoud in het javascript bestand.

<img width="320" alt="Schermafbeelding 2022-11-08 om 13 53 41" src="https://user-images.githubusercontent.com/89298385/200573003-a703dc3c-0595-4c3b-ae2a-a3a8ab06b689.png"><br> 

Voor de javascript wil ik mijn medestudent Luuk en docent Cyd bedanken voor de hulp en ontwikkeling van de bovenstaande code.
Zij hebben het mede mogelijk gemaakt.

## Integreren

Totaal heb ik negenentwintig updates uitgevoerd ter verbetering van de website.
Via Actions in de browser kon ik het uploadproces goed volgen en wist ik wanneer deploy gereed was, mijn laatste versie gegarandeert live stond. 

## Testen

Bij het valideren kwam bij alle pagina's op de volgende error uit. Het bleek dat ik in de subject="" attribuut spaties had gebruikt terwijl dat voor problemen had gezorgd. Ik stelde die vraag in onze Discord server in het kanaal code-vragen. Boudewijn kwam met de oplossing om in plaats van spaties %20 te gebruiken. Dit geeft uiteindelijk hetzelfde effect alleen werd dit volgens de validator als een erkende oplossing inderdaad gezien, tevens staat het zo ingesteld en valt het terug te vinden in de ascii tabel. 

<img width="1440" alt="Schermafbeelding 2022-11-02 om 17 01 02" src="https://user-images.githubusercontent.com/89298385/200577632-7a3caa18-a520-4106-afa0-cef45e983260.png">
<img width="480" alt="Schermafbeelding 2022-11-08 om 14 35 49" src="https://user-images.githubusercontent.com/89298385/200578620-793f5960-bcfa-4356-96e9-719c2706becc.png">



