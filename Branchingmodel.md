# Branchingmodel

Voor GIFTS-4-U Control Tower gebruiken we drie vaste branches: `develop`, `release` en `master`. Nieuwe functionaliteit, gewone bugfixes en spoedreparaties krijgen elk een eigen tijdelijke branch. Zo kunnen teamleden tegelijk werken en komen wijzigingen pas na controle in een gezamenlijke versie terecht.

De basis met `develop` en `release` is op 26 november 2026 ingericht op GitHub. `develop` is de standaardbranch. `develop` en `release` zijn beschermd: minimaal één goedkeurende review van een ander teamlid, de geslaagde CI-check `ci (printz-service)` en opgeloste reviewgesprekken zijn verplicht, ook voor beheerders. Nieuwe commits maken eerdere goedkeuringen ongeldig. Force-push en het verwijderen van deze vaste branches zijn geblokkeerd.

Beide branches zijn gestart vanaf de toenmalige `master`-commit `733aaf4`, waarvoor de CI geslaagd was. Dit is een technische startversie, geen bewijs van een productie-uitrol. De actuele automatische controles en nog niet ingerichte deployment staan in [CI/CD-pipeline](CI-CD-pipeline).

De correctie op dit model geeft `master` de rol van productiebranch. Dezelfde bescherming als op `develop` en `release`, plus een verplichte staginggoedkeuring, moet vóór gebruik van de productieroute op `master` worden ingericht en gecontroleerd. Deze documentatiewijziging configureert die voorzieningen niet en bewijst geen bestaande productie-uitrol.

## Branches en naamgeving

| Branch | Doel | Aftakken van | Samenvoegen naar |
| --- | --- | --- | --- |
| `feature/us-naam` | Een user story (US) of een afgebakend onderdeel daarvan realiseren. | `develop` | `develop` |
| `bugs/korte-omschrijving` | Een fout herstellen die kan wachten op de volgende normale release. | `develop` | `develop` |
| `hotfix/korte-omschrijving` | Een urgent productieprobleem herstellen. | De daadwerkelijk uitgerolde versie op `master` | Na staging en review naar `master`; daarna via PR terug naar `release` en `develop` |
| `develop` | Standaardbranch: goedgekeurde wijzigingen samenbrengen en gezamenlijk testen. | Gestart vanaf `733aaf4`. | `release`, zodra een versie klaar is |
| `release` | Releasekandidaat voor uitrol en acceptatietests op staging. | Via PR vanuit `develop` | Na staginggoedkeuring naar `master`; releasefixes ook terug naar `develop` |
| `master` | Goedgekeurde productieversie bijhouden. | Via goedgekeurde promotie vanuit `release` of een geteste hotfix | Productiedeployment; hotfixes ook terug naar `release` en `develop` |

`feature`, `bugs` en `hotfix` zijn voorvoegsels voor afzonderlijke werkbranches. We maken dus geen gedeelde branch met alleen de naam `bugs` of `hotfix`. `develop`, `release` en `master` zijn wel vaste branchnamen; we gebruiken geen `release/versienummer`-branches in dit model.

We schrijven namen in kleine letters, met koppeltekens en zonder spaties. De namen beginnen niet met `/`: de slash scheidt alleen het type en de beschrijving. Voorbeelden:

```text
feature/us-voorraad-bekijken
feature/us-12-voorraad-bekijken
bugs/onjuiste-voorraadstatus
hotfix/inloggen-onmogelijk
develop
release
master
```

Het nummer in een branchnaam is optioneel. De bijbehorende user story en het GitHub-issue worden altijd in de pull request vermeld. Is een user story te groot voor één overzichtelijke pull request, dan splitsen we deze in kleinere issues en branches, bijvoorbeeld `feature/us-12-voorraad-filteren`.

Ook analyse- en ontwerpwerk krijgt een issue, een eigen werkbranch en een PR naar `develop`. Gebruik bijvoorbeeld `feature/us-dhl-02-80-specificatie`. Voor een zelfstandige projecttaak kan het issue als herkenning dienen, zoals `feature/us-88-branchingmodel`.

## Overzicht van de wijzigingen

```mermaid
flowchart LR
    D[develop] -->|Nieuwe user story| F[feature/us-naam]
    F -->|PR en review| D
    D -->|Gewone bug| B[bugs/omschrijving]
    B -->|PR en review| D
    D -->|Release-PR en controles| R[release]
    M -->|Urgent productieprobleem| H[hotfix/omschrijving]
    H -->|Afzonderlijke stagingtest, review en PR| M
    R -->|Fix terugnemen via PR| D
    R -->|Vaste kandidaat uitrollen| S[Stagingserver]
    S -->|Acceptatietests en goedkeuring| A[Geteste versie vrijgegeven]
    A -->|PR release naar master| M[master]
    M -->|Goedgekeurde versie uitrollen| P[Productieserver]
    M -->|Hotfix via PR terugnemen| R
    M -->|Hotfix via PR terugnemen| D
```

Dit overzicht beschrijft de afgesproken route. De deployments en de acceptatiepoort moeten nog worden ingericht.

## Werken aan een user story

1. Kies een GitHub-issue dat aan de user story is gekoppeld. Controleer de acceptatiecriteria en spreek af wie het oppakt.
2. Haal de nieuwste versie van `develop` op en maak een featurebranch.
3. Voer de wijziging uit, maak kleine logische commits en test de acceptatiecriteria.
4. Push de branch en open een pull request met `develop` als doelbranch. Beschrijf de wijziging, het gekoppelde issue en hoe deze is getest.
5. Laat minimaal één ander teamlid de wijziging beoordelen. Los opmerkingen, mergeconflicten en mislukte controles op voordat de PR wordt gemerged.
6. Merge de goedgekeurde PR naar `develop`. Verwijder de tijdelijke branch wanneer het werk is afgerond en samengevoegd.

Voorbeeld met een schone lokale werkmap:

```bash
git switch develop
git pull --ff-only origin develop
git switch -c feature/us-voorraad-bekijken

# Voer wijzigingen uit en commit de relevante bestanden.
git push -u origin feature/us-voorraad-bekijken
```

## Gewone bugs en hotfixes

Een gewone fout krijgt een issue en een `bugs/`-branch vanaf `develop`. De oplossing gaat via een gereviewde PR terug naar `develop` en wordt onderdeel van de volgende release. Voeg waar passend een regressietest toe die controleert dat de fout niet terugkomt.

Een hotfix is bedoeld voor een urgent productieprobleem:

1. Maak een issue en een `hotfix/`-branch vanaf de daadwerkelijk uitgerolde versie op `master`. Beperk de wijziging tot de reparatie en test deze.
2. Test de exacte hotfixcommit en het bijbehorende artifact afzonderlijk op de stagingserver. Plan dit met het team; onderbreek zo nodig de gewone releaseacceptatie, zodat kandidaten elkaar niet overschrijven.
3. Open een PR van de hotfix naar `master`. Vereis dezelfde CI, teamreview en staginggoedkeuring als bij normale productiepromotie. Test opnieuw wanneer de gecombineerde versie verandert.
4. Merge na goedkeuring, tag de patchversie op `master` (bijvoorbeeld `v1.0.1`) en rol het op staging geteste artifact uit naar productie. Controleer het resultaat.
5. Neem de hotfix via PR's terug in zowel `release` als `develop`. Los conflicten op en voer CI opnieuw uit. Een gewijzigde releasekandidaat moet opnieuw worden geaccepteerd op staging.
6. Verwijder de hotfixbranch pas wanneer de reparatie op alle drie de vaste branches aanwezig is.

De hotfix begint op `master`, zodat een nog niet goedgekeurde kandidaat op `release` of onvoltooide functionaliteit op `develop` niet onbedoeld naar productie gaat.

## Een release maken

De route is **develop → release → stagingserver → acceptatie en goedkeuring → master → productieserver**. Staging en productie zijn omgevingen; er is geen extra `staging`-branch. Dit beschrijft de afgesproken route: deployments en de acceptatiepoort moeten nog worden ingericht.

1. Open een PR van `develop` naar `release` zodra de geplande wijzigingen klaar en getest zijn. Voeg tijdens deze PR geen nieuwe functionaliteit aan `develop` toe die buiten de release valt.
2. Merge na review en geslaagde CI. Leg de exacte releasecommit en het bijbehorende buildartifact vast en rol deze kandidaat uit naar de stagingserver.
3. Voer op staging acceptatie-, integratie- en regressietests uit. Leg resultaten en goedkeuring van een ander teamlid vast in de promotie-PR. Bevries de kandidaat op `release` tijdens acceptatie en promotie.
4. Mislukt een test, herstel de fout via een gereviewde fixbranch vanaf `release`. Merge terug naar `release` en via een PR ook naar `develop`. Rol de nieuwe kandidaat opnieuw uit naar staging; eerdere acceptatie geldt niet voor een gewijzigde versie.
5. Open na geslaagde stagingtests een PR van `release` naar `master`. Controleer dat de inhoud overeenkomt met de geteste kandidaat en dat CI, review en staginggoedkeuring aanwezig zijn. Verandert `release` of de gecombineerde inhoud door wijzigingen op `master`, test dan opnieuw op staging vóór promotie.
6. Merge met behoud van geschiedenis en maak de definitieve versietag op de goedgekeurde productiecommit op `master`, bijvoorbeeld `v1.0.0`. Vermeld in de release notes de relatie met de geteste releasecommit en het artifact.
7. Rol dezelfde geteste versie uit naar productie en voer een controle na deployment uit. Registreer de daadwerkelijk uitgerolde versie. Een merge of tag betekent nog niet dat de uitrol is geslaagd.

Gebruik `vMAJOR.MINOR.PATCH`: major voor incompatibele wijzigingen, minor voor compatibele nieuwe functionaliteit en patch voor compatibele foutoplossingen. Staging krijgt een herkenbare kandidaatversie; de definitieve productietag staat op `master`.

## Pull requests en kwaliteit

- Rechtstreeks pushen naar `develop`, `release` en `master` is niet de werkwijze. Wijzigingen gaan via een pull request.
- Minimaal één ander teamlid beoordeelt en keurt de PR goed voordat deze wordt gemerged.
- De beschrijving vermeldt de user story, het issue, de wijziging en de uitgevoerde tests. Noteer ook wat nog niet getest kon worden.
- Verplichte CI-controles moeten slagen. Een mislukte build of test wordt eerst opgelost.
- Behoud bij merges tussen `develop`, `release` en `master` de gedeelde geschiedenis met een mergecommit; voorkom squashmerges tussen deze vaste branches.
- De bescherming van `develop` en `release` dwingt één review, de check `ci (printz-service)` en opgeloste reviewgesprekken af. Dit geldt ook voor beheerders.
- Een PR hoeft niet automatisch alle commits van de doelbranch in de bronbranch op te nemen. Zo kan `release` terug naar `develop` worden gemerged zonder onuitgebrachte functionaliteit op `release` te zetten. Als de doelbranch tijdens de review verandert, controleer de gecombineerde versie opnieuw en voer de CI opnieuw uit voordat je merget.

`develop` is de standaardbranch. Gebruik `Closes #123` in een PR naar `develop` om het bijbehorende issue na merge automatisch te sluiten. Een PR alleen naar `release` of `master` sluit het issue nog niet automatisch; sluit het pas na de terugmerge naar `develop` via de gekoppelde PR, of na controle handmatig.

## Koppeling met CI/CD

De bestaande workflow `.github/workflows/ci.yml` start bij iedere push en pull request. Er is geen branchfilter, dus nieuwe werkbranches, `develop`, `release` en `master` vallen onder dezelfde trigger. De huidige matrix bevat uitsluitend `printz-service`.

| Moment | Controles en resultaat |
| --- | --- |
| Push op een werkbranch en PR naar `develop`, `release` of `master` | Voor Printz: `npm ci`, `npm run lint`, `npm run build`, `npm test`. De check is `ci (printz-service)`. |
| Merge naar `develop`, `release` of `master` | De push op de doelbranch start dezelfde Printz-controles opnieuw. |
| Release-PR | De automatische Printz-controles plus een handmatige acceptatiecontrole en controle van release notes. Een groene check bewijst nog niet dat alle services werken. |
| Goedgekeurde productietag op `master` | Versie identificeren. De workflow publiceert momenteel geen buildartifact en voert geen deployment uit. |

Zie [CI/CD-pipeline](CI-CD-pipeline) voor het sequencediagram, verantwoordelijkheid bij mislukte builds en de resterende uitbreidingen naar andere services, integratietests en deployment.

## Overgang van de oude werkwijze

`master` krijgt de rol van productiebranch en is niet langer alleen historische context. Nieuwe ontwikkeling gaat naar `develop`; alleen goedgekeurde releasepromoties en op staging geteste hotfixes gaan naar `master`.

De eerder op 26 november openstaande PR's #74, #82, #83 en #87 zijn naar `develop` omgezet zonder wijzigingen aan hun inhoudelijke diff. Werkbranches die al bestonden, zoals `product/73-system-context` en `86-frontend-setup`, mogen hun oude naam behouden tot het werk is afgerond. Nieuwe branches volgen de namen op deze pagina. Het hernoemen van andermans actieve branch is dus niet nodig.

Werk je lokaal nog op `main` of `master`, commit dan eerst je eigen werk op een werkbranch. Haal daarna de remote branches op met `git fetch origin` en schakel naar een lokale `develop` die `origin/develop` volgt. Maak nieuwe taken vanaf de bijgewerkte `develop`; overschrijf geen ongecommit werk.
