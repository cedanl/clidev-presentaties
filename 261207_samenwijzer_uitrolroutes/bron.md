---
titel: SamenWijzer: Technische Implementatie
project: SamenWijzer
publiek: stuurgroep Datacoalitie, ter informatie; bijlage als achtergrond
kernboodschap: De Digitale Gids gaat de komende periode live in een proeftuin bij SURF; voor uitbreiding met gevoelige data ontwerpen we een route binnen de instelling, en met EduGenAI starten we een verkenning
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
Hoe de Digitale Gids veilig bij studenten en begeleiders komt
Corneel den Hartogh & Ed de Feber · 7 december 2026
Notes: Ter informatie voor de stuurgroep. We laten zien welke kant we op gaan met de technische implementatie van SamenWijzer, te beginnen bij de Digitale Gids. Bron: discussienotitie Ed (30-11-2026) en het overleg van 1 december (Corneel, Ed, Tomer).

## Slide 2 — De Digitale Gids beantwoordt vragen over **de eigen OER**
type: split
deel: Vertrekpunt
De Digitale Gids is de eerste stap van SamenWijzer. Studenten en begeleiders stellen in gewone taal vragen over hun eigen onderwijs- en examenregeling (OER). De Gids baseert het antwoord op de OER, het kwalificatiedossier en andere documenten van de instelling.

De instellingen hebben de OER's aangeleverd; de kwalificatiedossiers zijn openbaar beschikbaar via SBB. Na de kerstvakantie testen studieloopbaanbegeleiders de Gids.
Notes: Referentiepatroon ref-b-tegel (illustratie boeken). Bron: notitie (intro); verslag 1-12 (OER's aangeleverd, kwalificatiedossiers openbaar van SBB, SLB'ers testen na de kerstvakantie); stuurgroeppagina (hoofdfase 1 = Digitale gids). Achtergrond: OER's van 11 instellingen, circa 950 documenten.

## Slide 3 — Een mogelijk vervolg: **de voortgangsmonitor**
type: split
deel: Vertrekpunt
Een mogelijke volgende fase is de voortgangsmonitor. Daarin koppelt SamenWijzer summatieve studiedata uit het studentinformatiesysteem, zoals behaalde resultaten, aan het aanbod van ondersteuning, zoals bijles en coaching. Zo zien student en studieloopbaanbegeleider waar de student staat en welke ondersteuning past.

Welke gegevens hiervoor precies nodig zijn en hoe deze kunnen worden gekoppeld, inventariseren we met de instellingen. Het gaat dan sowieso om persoonsgegevens, en dat vraagt een andere vorm van borging dan nu.
Notes: Referentiepatroon ref-b-tegel (illustratie afstudeerhoed). Potentieel vervolg, nog geen besluit. Bron: stuurgroeppagina (hoofdfase 2 = Voortgangsmonitor: koppeling met summatieve studiedata uit het SIS en een catalogus met hulpmiddelen (bijles/coaching); tussenfases in inventarisatie met informatiemanagers en privacy officers); verslag 1-12 (vervolgfases met studentdata vragen een andere hosting). Afgeleid: 'zoals behaalde resultaten' als voorbeeld van summatieve data.

## Slide 4 — Een werkend prototype, **nog geen dienst**
type: split
deel: Vertrekpunt
De Digitale Gids werkt en laat zien wat mogelijk is. Hij draait nu als proefopstelling, ingericht om snel te ontwikkelen en te demonstreren.

Voor gebruik door instellingen is meer nodig: veilig beheer door een organisatie, inloggen met een eigen account en verantwoorde verwerking door een taalmodel binnen Europa. Daarom kiezen we nu een vaste plek.
Notes: Referentiepatroon ref-b-tegel (illustratie laptop-dashboard). Bewust niet specifiek. Achtergrond voor vragen: draait nu op Fly.io via een persoonlijk account, achter één gedeeld wachtwoord, met Claude via de directe Anthropic-API (verwerking VS/wereldwijd). Bron: notitie §01.

## Slide 5 — Drie routes, elk met **een eigen rol**
type: cards
deel: Vertrekpunt
1. **Proeftuin bij SURF** · komende periode live. Voor demonstratie, testen en doorontwikkeling. Zonder persoonsgegevens.
2. **Binnen de instelling** · komende periode ontwerpen. Voor uitbreiding met gevoelige data.
3. **Via EduGenAI** · we starten een verkenning. Of SamenWijzer op termijn binnen de AI-dienst van SURF kan landen.

Wie wat doet per route: zie de bijlage.
Notes: Referentiepatroon ref-a-opties (drie kaarten naast elkaar, uit referentie A). Ed's notitie had scenario's A/B/C; deze routes zijn daarop gebaseerd maar anders ingedeeld. Bron: verslag 1-12 (besluiten), toelichting Corneel.

## Slide 6 — Een **proeftuin** bij SURF
type: sectie
deel: Route 1
Route 1 · komende periode live
Notes: Referentiepatroon ref-b-scheider.

## Slide 7 — Route 1 draait **binnen Europa** bij SURF
type: split
deel: Route 1
De Digitale Gids draait als container op het SURF Developer Platform (Kubernetes). Gebruikers loggen in via hun instelling met SURF Access. Npuls (CEDA) financiert de proeftuin.

Voor het taalmodel gebruiken we de Microsoft-omgeving van SURF, met OpenAI-modellen, net als EduGenAI. Daarnaast testen we de komende maanden open modellen via de AI Hub van SURF. Alle verwerking blijft binnen Europa.
Notes: Referentiepatroon ref-b-tegel (illustratie servers). Bron: verslag 1-12 (besluit: hosting bij SURF (SDP) met login via de instelling (verslag noemt SRAM; Corneel: SURF Access), naar het model van de Open Onderwijsdata-chat; eigen API-keys via de SURF Azure-omgeving; Claude via Foundry draait nog niet binnen Europa, OpenAI via Microsoft wel; AI Hub-modellen eerst goed testen). Financiering Npuls (CEDA) en Kubernetes op SDP: toelichting Corneel.

## Slide 8 — De proeftuin is **geen productie-omgeving**
type: split
deel: Route 1
In de proeftuin worden geen persoonsgegevens verwerkt. Bij het inloggen krijgen gebruikers een melding dat ze geen persoonsgegevens mogen delen. Gebruikersgegevens slaan we niet op; gesprekken hooguit geanonimiseerd.

De proeftuin is daarmee geschikt voor demonstratie, testen en doorontwikkeling. Hij is niet bedoeld voor de voortgangsmonitor met studiedata uit het studentinformatiesysteem, en niet voor grootschalig gebruik.
Notes: Referentiepatroon ref-b-tegel (illustratie scan-vergrootglas). Bron: toelichting Corneel; verslag 1-12 (optie A niet geschikt voor de volgende fases met privacygevoelige studentdata; studentlogins met opleiding en niveau leveren al snel herleidbare data op; verwerkersovereenkomst kan SURF op korte termijn niet regelen); stuurgroeppagina (fase 2 = voortgangsmonitor met summatieve studiedata uit het SIS).

## Slide 9 — De instelling draait **SamenWijzer**
type: sectie
deel: Route 2
Route 2 · komende periode ontwerpen
Notes: Referentiepatroon ref-b-scheider.

## Slide 10 — Route 2: de data blijft **binnen de instelling**
type: split
deel: Route 2
Zodra persoonsgegevens meedoen, draait SamenWijzer binnen de instelling, net als de Uitnodigingsregel. Dat wordt de standaardroute.

CEDA levert de container, instructies en technische handleidingen. De instelling beheert SamenWijzer in de eigen IT-omgeving, met een verbinding naar de AI Hub van SURF AI of naar een eigen taalmodel. Binnen de Datacoalitie verkennen we met de instellingen wat er verder nodig is voor adoptie.
Notes: Referentiepatroon ref-b-tegel (illustratie schoolgebouw). Komt overeen met scenario C uit de notitie (eigen container). Bron: toelichting Corneel; notitie §02 C en §05 (pakket leverbaar maken: registry, installatiehandleiding, inlaadhulpmiddel, versie- en patchbeleid, supportafspraak); verslag 1-12.

## Slide 11 — Wat route 2 vraagt **van de instelling**
type: cards
deel: Route 2
- **IT-capaciteit** · De container veilig draaien, updates vanuit CEDA verwerken en koppelen met lokale data.
- **Taalmodel** · Verbinding met de AI Hub of met een taalmodel naar eigen keuze.
- **Privacy** · Vanaf de voortgangsmonitor: minimalisatie van data en waar nodig een DPIA.
- **Inloggen** · Koppeling met de accounts van de instelling, bijvoorbeeld Microsoft Entra ID of SURF Access.

Wie wat doet per route: zie de bijlage.
Notes: Referentiepatroon ref-a-kaarten-g4. Bron: notitie §04 en §05 (eigen container: instelling host, installeert updates, sluit contract voor taalmodel; echt inloggen via instellingsaccount); toelichting Corneel (koppelen met lokale data, minimalisatie, SURF Access).

## Slide 12 — Verkenning met **EduGenAI**
type: sectie
deel: Route 3
Route 3 · we starten een verkenning
Notes: Referentiepatroon ref-b-scheider.

## Slide 13 — Route 3: SamenWijzer **binnen EduGenAI**
type: split
deel: Route 3
EduGenAI, de AI-dienst van SURF, biedt vanaf september 2027 een eigen omgeving per instelling. SamenWijzer zou daarin als uitbreiding kunnen landen; de verwerkersovereenkomst is dan al geregeld.

**Dit is op dit moment nog niet mogelijk.** Het hangt af van de doorontwikkeling en prioritering van EduGenAI. In het komende halfjaar verkennen we wat er met SURF AI mogelijk is, en op welke termijn.
Notes: Referentiepatroon ref-b-tegel (illustratie verrekijker). Bron: verslag 1-12 (logica van SamenWijzer als add-on, MCP en persona, in EduGenAI; verwerkersovereenkomst dan al geregeld; verkennen in het komende halfjaar); toelichting Corneel (omgeving per instelling vanaf september 2027; afhankelijk van doorontwikkeling en prioritering EduGenAI).

## Slide 14 — Wat we in route 3 **verkennen**
type: split
deel: Route 3
Naast de projectmatige verkenning van de doorontwikkeling en prioriteiten van EduGenAI kijken we naar technische standaardisatie in de interactie met taalmodellen.

**LiteLLM API.** Eén standaardkoppelvlak voor de verbinding met verschillende taalmodellen.

**Model Context Protocol (MCP).** Een open standaard om gegevens uit andere systemen te koppelen, zoals de OER of studiedata. EduGenAI staat dit nu nog niet toe.

**Een persona voor de student.** Een vaste instructie voor hoe de assistent met de student communiceert, afgestemd op het taalniveau (niveau 1 tot 4).
Notes: Referentiepatroon ref-b-tegel (illustratie netwerk-blokken). Bron: toelichting Corneel (naast de projectmatige verkenning kijken we naar technische standaardisatie: LiteLLM API als standaardkoppelvlak voor taalmodellen; MCP voor het koppelen van data en een persona voor interactie met de student worden verkend in route 3); verslag 1-12 (SamenWijzer-logica als add-on, MCP en persona; MCP's nog niet toegestaan; onduidelijk of adaptief taalniveau 1 tot 4 goed genoeg werkt). Uitleg van MCP is algemene kennis.

## Slide 15 — Wat we **het komende halfjaar** doen
type: steps
deel: Planning
1. **Proeftuin live** · De Digitale Gids live op het SURF Developer Platform, testen met studieloopbaanbegeleiders en taalmodellen via SURF en de AI Hub vergelijken.
2. **Route 2 ontwerpen** · Container en handleidingen gereedmaken; met deelnemende instellingen verkennen wat adoptie vraagt.
3. **EduGenAI verkennen** · Met SURF nagaan of SamenWijzer daar kan landen, met standaarden als LiteLLM en MCP en een persona. We verkennen of dit potentieel mogelijk is.
Notes: Referentiepatroon ref-c-genummerd. Bron: verslag 1-12 (actiepunten: verhuizing naar SDP inplannen in de komende sprints; EduGenAI verkennen in het komende halfjaar; AI Hub eerst goede tests; SLB'ers testen na de kerstvakantie); toelichting Corneel.

## Slide 16 — Onderwijs bewegen.
type: eind
Notes: Afsluiter uit de frame (Einddia, CC BY-SA). De bijlage staat erna, als achtergrond; niet bedoeld om te bespreken.

## Slide 17 — **Bijlage**
type: sectie
deel: Bijlage
Achtergrond bij de routes
Notes: Referentiepatroon ref-b-scheider. Niet bedoeld om te bespreken; achtergrond, onder meer voor informatiemanagers, privacy officers en IT.

## Slide 18 — Wie doet wat **per route**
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
Notes: Referentiepatroon ref-a-tabel. Gebaseerd op notitie §04 (Wie doet wat), omgezet naar de drie routes. 'Taalmodel: toegang en kosten' = wie het contract met de aanbieder van het taalmodel heeft en de tokens betaalt. Route 3 is potentieel; alles daar is onder voorbehoud. Afgeleid: 'Niet nodig zonder persoonsgegevens' bij route 1.
