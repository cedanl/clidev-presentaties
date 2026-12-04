---
titel: SamenWijzer: Technische Implementatie
project: SamenWijzer
publiek: stuurgroep Datacoalitie, ter informatie; bijlage voor de werkgroep
kernboodschap: De Digitale Gids gaat nu naar een veilige proeftuin bij SURF; zodra persoonsgegevens meedoen, draait SamenWijzer binnen de instelling, en EduGenAI verkennen we als mogelijke derde route
vorm: html
fancy: B
duur: 20
spreker: Corneel den Hartogh, Ed de Feber
datum: 2026-12-07
vaste-slides: nee
bronnen: sources/uitrolscenarios-digitale-gids(1).docx, https://github.com/cedanl/meetings-as-data/blob/main/verslagen/2026/2026-12-01-bespreken-architectuur-scenario-s-samenwijzer.md, https://datagedrevenonderzoekmbo.nl/stuurgroep-informatie-use-case-samenwijzer-slimme-hulp-voor-jouw-studiepad/, https://github.com/cedanl/samenwijzer
---

## Slide 1 — SamenWijzer: Technische Implementatie
type: titel
Hoe de Digitale Gids veilig bij studenten en begeleiders komt.
Corneel den Hartogh & Ed de Feber · 7 december 2026
Notes: Ter informatie voor de stuurgroep. We laten zien welke kant we op gaan met de technische implementatie van SamenWijzer, te beginnen bij de Digitale Gids. Bron: discussienotitie Ed (30-11-2026) en het overleg van 1 december (Corneel, Ed, Tomer).

## Slide 2 — De Digitale Gids beantwoordt vragen over **de eigen OER**
type: split
deel: Vertrekpunt
De Digitale Gids is de eerste stap van SamenWijzer. Studenten en begeleiders stellen in gewone taal vragen over hun eigen onderwijs- en examenregeling (OER). De Gids zoekt het antwoord in de OER, het kwalificatiedossier en andere documenten van de instelling.

De OER's zijn aangeleverd door de instellingen; de kwalificatiedossiers komen openbaar van SBB. Na de kerstvakantie testen studieloopbaanbegeleiders de Gids.
Notes: Referentiepatroon ref-b-tegel (illustratie boeken). Bron: notitie §intro; verslag 1-12 (OER's aangeleverd, kwalificatiedossiers openbaar van SBB, SLB'ers testen na de kerstvakantie); stuurgroeppagina: hoofdfase 1 = Digitale gids. In de Gids zitten nu OER's van 11 instellingen (circa 950 documenten), niet op de slide.

## Slide 3 — Een mogelijk vervolg: **de voortgangsmonitor**
type: split
deel: Vertrekpunt
Een mogelijke volgende fase is de voortgangsmonitor. SamenWijzer koppelt dan summatieve studiedata uit het studentinformatiesysteem, zoals behaalde resultaten, aan een overzicht van hulp zoals bijles en coaching. Student en studieloopbaanbegeleider zien zo waar de student staat en welke ondersteuning past.

Welke gegevens hiervoor precies nodig zijn en hoe deze kunnen worden gekoppeld, inventariseren we met de instellingen. Het gaat dan sowieso om persoonsgegevens, en dat vraagt een andere vorm van borging dan nu.
Notes: Referentiepatroon ref-b-tegel (illustratie afstudeerhoed). Potentieel vervolg, nog geen besluit. Bron: stuurgroeppagina (hoofdfase 2 = Voortgangsmonitor: koppeling met summatieve studiedata uit het SIS en een catalogus met hulpmiddelen (bijles/coaching); doel: student en SLB'er inzicht en advies over leermogelijkheden inclusief passende hulp; tussenfases in inventarisatie met informatiemanagers en privacy officers); verslag 1-12 (vervolgfases met summatieve en formatieve studentdata vragen een andere hosting; haalbaarheid formatieve fase hangt af van datakwaliteit). Afgeleid: 'zoals behaalde resultaten' als voorbeeld van summatieve data. Het prototype in cedanl/samenwijzer laat dit al zien op synthetische data (voortgang per kerntaak en werkproces, risicosignalering).

## Slide 4 — Een werkend prototype, **nog geen dienst**
type: split
deel: Vertrekpunt
De Gids werkt en laat goed zien wat er kan. Hij draait nu als proefopstelling, ingericht om snel te bouwen en te laten zien.

Voor gebruik door instellingen is meer nodig: veilig beheer door een organisatie, inloggen met een eigen account, en verantwoorde verwerking door een taalmodel binnen Europa. Daarom kiezen we nu een vaste plek.
Notes: Referentiepatroon ref-b-tegel (illustratie laptop-dashboard). Bewust niet specifiek (wens Corneel). Achtergrond voor vragen: draait nu op Fly.io via een persoonlijk account, achter één gedeeld wachtwoord, met Claude via de directe Anthropic-API (verwerking VS/wereldwijd). Bron: notitie §01.

## Slide 5 — Drie routes, elk met **een eigen rol**
type: cards
deel: Vertrekpunt
1. **Proeftuin bij SURF** · komende periode live. Voor demo, testen en doorontwikkeling. Zonder persoonsgegevens.
2. **Binnen de instelling** · komende periode ontwerpen. Voor uitbreiding met gevoelige data.
3. **Via EduGenAI** · we starten een verkenning. We verkennen of SamenWijzer later in de AI-dienst van SURF kan landen.

Wie wat doet per route: zie de bijlage.
Notes: Referentiepatroon ref-a-opties (drie kaarten naast elkaar, uit referentie A). Ed's notitie had scenario's A/B/C; deze routes zijn daarop gebaseerd maar anders ingedeeld (zie bijlage). Bron: verslag 1-12 (besluiten), toelichting Corneel.

## Slide 6 — Straks: een **proeftuin** bij SURF
type: sectie
deel: Proeftuin
Route 1 · komende periode live
Notes: Referentiepatroon ref-b-scheider.

## Slide 7 — Route 1 draait **binnen Europa** bij SURF
type: split
deel: Proeftuin
De Gids komt als container op het SURF Developer Platform, waar hij in Kubernetes draait. Gebruikers loggen in via hun instelling (SURF Access). De proeftuin wordt gefinancierd door Npuls (CEDA).

Het taalmodel spreken we aan via de Microsoft-omgeving van SURF: OpenAI-modellen, net als EduGenAI. Daarnaast testen we de komende maanden open modellen via de SURF AI Hub. Alles blijft binnen Europa.
Notes: Referentiepatroon ref-b-tegel (illustratie servers). Bron: verslag 1-12 (besluit: hosting bij SURF (SDP) met login via de instelling (verslag noemt SRAM; Corneel: SURF Access), naar het model van de Open Onderwijsdata-chat; eigen API-keys via de SURF Azure-omgeving; Claude via Foundry draait nog niet binnen Europa, OpenAI via Microsoft wel; AI Hub-modellen nog te zwak, eerst goede tests). Financiering door Npuls (CEDA): toelichting Corneel. Kubernetes op SDP: toelichting Corneel.

## Slide 8 — De proeftuin is **geen productie-omgeving**
type: split
deel: Proeftuin
In de proeftuin horen geen persoonsgegevens. Gebruikers krijgen bij het inloggen een melding dat ze geen persoonsgegevens mogen delen. Gegevens van gebruikers slaan we niet op; gesprekken hooguit geanonimiseerd.

Daarmee is de proeftuin geschikt voor demo, testen en doorontwikkeling. Hij is niet bedoeld voor fase 2 van SamenWijzer, met studiedata uit het studentinformatiesysteem, en niet voor grootschalig gebruik.
Notes: Referentiepatroon ref-b-tegel (illustratie scan-vergrootglas of verrekijker). Bron: toelichting Corneel; verslag 1-12 (optie A niet geschikt voor de volgende fases met privacygevoelige studentdata; studentlogins met opleiding en niveau leveren al snel herleidbare data op; verwerkersovereenkomst kan SURF op korte termijn niet regelen); stuurgroeppagina (fase 2 = voortgangsmonitor met summatieve studiedata uit het SIS).

## Slide 9 — Straks: SamenWijzer **bij de instelling**
type: sectie
deel: Instellingen
Route 2 als standaard · route 3 als verkenning
Notes: Referentiepatroon ref-b-scheider.

## Slide 10 — Route 2: de data blijft **binnen de instelling**
type: split
deel: Instellingen
Zodra persoonsgegevens meedoen, draait SamenWijzer binnen de instelling, net als de Uitnodigingsregel. Dat is de standaardroute.

CEDA levert de container, instructies en technische handleidingen. De instelling draait hem in de eigen IT-omgeving, met een verbinding met de AI Hub van SURF AI of met een eigen taalmodel. Binnen de Datacoalitie verkennen we met instellingen wat er nog meer nodig is voor adoptie.

Wat route 2 vraagt van de instelling: zie de bijlage.
Notes: Referentiepatroon ref-b-tegel (illustratie schoolgebouw). Komt overeen met scenario C uit Ed's notitie (eigen container). Bron: toelichting Corneel; notitie §02 C en §05 (pakket leverbaar maken: registry, installatiehandleiding, inlaadhulpmiddel, versie- en patchbeleid, supportafspraak); verslag 1-12 (C kan worden geboden; voor privacygevoelige fases is B of C nodig).

## Slide 11 — Route 3: EduGenAI is **een verkenning**
type: split
deel: Instellingen
EduGenAI, de AI-dienst van SURF, krijgt vanaf september 2027 een eigen omgeving per instelling. SamenWijzer zou daarin kunnen landen als uitbreiding. De verwerkersovereenkomst is dan al geregeld.

Dit is nu nog niet mogelijk. Het hangt af van de doorontwikkeling en prioriteiten van EduGenAI. Het komend halfjaar starten we een verkenning naar wat er met SURF AI mogelijk is, en op welke termijn.
Notes: Referentiepatroon ref-b-tegel (illustratie verrekijker). Bron: verslag 1-12 (logica van SamenWijzer als add-on, MCP en persona, in EduGenAI; verwerkersovereenkomst dan al geregeld; MCP's nog niet toegestaan; onduidelijk of adaptief taalniveau 1-4 goed werkt; optie B met EduGenAI verkennen in het komende halfjaar); toelichting Corneel (tenant per instelling vanaf september 2027; afhankelijk van doorontwikkeling en prioritering EduGenAI).

## Slide 12 — Wat we **het komende halfjaar** doen
type: steps
deel: Instellingen
1. **Proeftuin live** · De Gids naar het SURF Developer Platform, testen met studieloopbaanbegeleiders, OpenAI via SURF en de AI Hub vergelijken.
2. **Route 2 voorbereiden** · Container en handleidingen leverbaar maken; met deelnemende instellingen verkennen wat adoptie vraagt.
3. **EduGenAI verkennen** · Met SURF nagaan of SamenWijzer daar later kan landen. We verkennen of dit potentieel mogelijk is.
Notes: Referentiepatroon ref-c-genummerd. Bron: verslag 1-12 (actiepunten: verhuizing naar SDP inplannen in de komende sprints; optie met EduGenAI verkennen in het komende halfjaar; open source modellen via AI Hub eerst goede tests ontwerpen; SLB'ers testen na de kerstvakantie); toelichting Corneel.

## Slide 13 — Onderwijs bewegen.
type: eind
Notes: Afsluiter uit de frame (Einddia, CC BY-SA). De bijlage staat erna, als achtergrond voor de werkgroep; niet bedoeld om te bespreken.

## Slide 14 — **Bijlage**
type: sectie
deel: Bijlage
Achtergrond bij de routes
Notes: Referentiepatroon ref-b-scheider. Niet bedoeld om te bespreken; achtergrond, onder meer voor informatiemanagers, privacy officers en IT.

## Slide 15 — Wie doet wat **per route**
type: table
deel: Bijlage
| | Route 1 · Proeftuin | Route 2 · Instelling | Route 3 · EduGenAI |
|---|---|---|---|
| Hosting en beheer | CEDA, in de SURF-omgeving | Instelling | SURF, omgeving per instelling |
| Updates | CEDA | CEDA levert, instelling installeert | Nog te verkennen |
| Inloggen | SURF Access | Via de instelling | SURF Access |
| Taalmodel: toegang en kosten | CEDA, in lijn met EduGenAI | Instelling: AI Hub of taalmodel naar eigen keuze | Via EduGenAI |
| Persoonsgegevens | Nee | Ja | In lijn met afspraken met EduGenAI |
| Legal & Compliance | Niet nodig zonder persoonsgegevens | Tenminste een DPIA | In lijn met afspraken met EduGenAI |
Notes: Referentiepatroon ref-a-tabel. Gebaseerd op notitie §04 (Wie doet wat), omgezet naar de drie routes. "Taalmodel: toegang en kosten" = wie het contract met de aanbieder van het taalmodel heeft en de tokens betaalt. Route 3 is potentieel; alles daar is onder voorbehoud. Afgeleid: "Niet nodig zonder persoonsgegevens" is onze lezing, de DPIA-vraag blijft bij de privacy officers.

## Slide 16 — Wat route 2 vraagt **van de instelling**
type: cards
deel: Bijlage
- **IT-capaciteit** · De container veilig draaien, updates vanuit CEDA verwerken en koppelen met lokale data.
- **Taalmodel** · Verbinding met de AI Hub of met een taalmodel naar eigen keuze.
- **Privacy** · Vanaf de voortgangsmonitor: minimalisatie van data en waar nodig een DPIA.
- **Inloggen** · Koppeling met de accounts van de instelling, bijvoorbeeld Microsoft Entra ID of SURF Access.
Notes: Referentiepatroon ref-a-kaarten-g4. Bron: notitie §04 en §05 (eigen container: instelling host, installeert updates, sluit contract voor taalmodel, verwerkersovereenkomst met AI-leverancier; echt inloggen via SURFconext of Entra ID).
