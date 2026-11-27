# Branchingmodel

De ontwikkelwerkwijze voor GIFTS-4-U Control Tower loopt tot en met `release`, met `develop` als integratiebranch. `master` is de uiteindelijke productiebranch. De verdere productiegang valt buiten deze uitwerking. Nieuwe functionaliteit, gewone bugfixes en spoedreparaties krijgen elk een eigen tijdelijke branch. Zo kunnen teamleden tegelijk werken en komen wijzigingen pas na controle in een gezamenlijke versie terecht.

Dit model is op 26 november 2026 ingericht op GitHub. `develop` is de standaardbranch. `develop` en `release` zijn beschermd: minimaal één goedkeurende review van een ander teamlid, de geslaagde CI-check `ci (printz-service)` en opgeloste reviewgesprekken zijn verplicht, ook voor beheerders. Nieuwe commits maken eerdere goedkeuringen ongeldig. Force-push en het verwijderen van deze vaste branches zijn geblokkeerd.

Beide branches zijn gestart vanaf de toenmalige `master`-commit `733aaf4`, waarvoor de CI geslaagd was. Dit is een technische startversie, geen bewijs van een productie-uitrol. De actuele automatische controles en nog niet ingerichte deployment staan in [CI/CD-pipeline](CI-CD-pipeline).

## Branches en naamgeving

| Branch | Doel | Aftakken van | Samenvoegen naar |
| --- | --- | --- | --- |
| `feature/Rxx-US-yy` | Een user story met ID `Rxx-US-yy` of een afgebakend onderdeel daarvan realiseren. | `develop` | `develop` |
| `bugs/korte-omschrijving` | Een fout herstellen die kan wachten op de volgende normale release. | `develop` | `develop` |
| `hotfix/korte-omschrijving` | Een urgent probleem in de releasekandidaat herstellen. | `release` | Eerst `release`, daarna ook `develop` |
| `develop` | Standaardbranch: goedgekeurde wijzigingen samenbrengen en gezamenlijk testen. | Gestart vanaf `733aaf4`. | `release`, zodra een versie klaar is |
| `release` | Gecontroleerde releasekandidaat bewaren; eindpunt van deze ontwikkelwerkwijze. | Gestart vanaf `733aaf4`; volgende updates via release- of hotfix-PR. | `develop`, wanneer releasefixes moeten worden teruggenomen |

`feature`, `bugs` en `hotfix` zijn voorvoegsels voor afzonderlijke werkbranches. We maken dus geen gedeelde branch met alleen de naam `bugs` of `hotfix`. `develop` en `release` zijn wel vaste branchnamen; we gebruiken geen `release/versienummer`-branches in dit model.

We schrijven het story-ID precies zoals in het issue (`R01-US-01`, `R01-US-02`, `R02-US-01`); de rest van de naam is kleine letters, met koppeltekens en zonder spaties. De namen beginnen niet met `/`: de slash scheidt alleen het type en de beschrijving. Voorbeelden:

```text
feature/R01-US-01-bestelling-plaatsen
feature/R01-US-02-particuliere-bestelling
feature/R02-US-01-bezorgadres
feature/WEBSETUP-US-01-webshop-service-setup
bugs/onjuiste-voorraadstatus
hotfix/inloggen-onmogelijk
develop
release
```

`Rxx` is de requirement, bijvoorbeeld `R01`; `US-yy` is de user story binnen die requirement. Het story-ID is verplicht, de korte omschrijving erna is optioneel. De bijbehorende user story en het GitHub-issue worden altijd in de pull request vermeld. Is een user story te groot voor één overzichtelijke pull request, dan splitsen we deze in kleinere issues met eigen story-ID's.

Ook analyse- en ontwerpwerk krijgt een issue, een eigen werkbranch en een PR naar `develop`. Zonder `Rxx-US-yy`-ID gebruiken we het issue-nummer als herkenning, bijvoorbeeld `feature/us-181-fds-catalog`. Voor een enabler met een eigen ID, zoals [#205](https://github.com/Immanuel-Cairo/gifts4u-control-tower/issues/205), gebruiken we `WEBSETUP-US-01`.

## Overzicht van de wijzigingen

```mermaid
flowchart LR
    D[develop] -->|Nieuwe user story| F[feature/Rxx-US-yy]
    F -->|PR en review| D
    D -->|Gewone bug| B[bugs/omschrijving]
    B -->|PR en review| D
    D -->|Release-PR en controles| R[release]
    R -->|Urgent probleem| H[hotfix/omschrijving]
    H -->|PR en review| R
    R -->|Fix terugnemen via PR| D
    M[master: uiteindelijke productie, buiten deze uitwerking]
```

## Werken aan een user story

1. Kies een GitHub-issue dat aan de user story is gekoppeld. Controleer de acceptatiecriteria en spreek af wie het oppakt.
2. Haal de nieuwste versie van `develop` op en maak een featurebranch met het story-ID, bijvoorbeeld `feature/R01-US-01-bestelling-plaatsen`.
3. Voer de wijziging uit, maak kleine logische commits en test de acceptatiecriteria.
4. Push de branch en open een pull request met `develop` als doelbranch. Beschrijf de wijziging, het gekoppelde issue en hoe deze is getest.
5. Laat minimaal één ander teamlid de wijziging beoordelen. Los opmerkingen, mergeconflicten en mislukte controles op voordat de PR wordt gemerged.
6. Merge de goedgekeurde PR naar `develop`. Verwijder de tijdelijke branch wanneer het werk is afgerond en samengevoegd.

Voorbeeld met een schone lokale werkmap:

```bash
git switch develop
git pull --ff-only origin develop
git switch -c feature/R01-US-01-bestelling-plaatsen

# Voer wijzigingen uit en commit de relevante bestanden.
git push -u origin feature/R01-US-01-bestelling-plaatsen
```

## Gewone bugs en hotfixes

Een gewone fout krijgt een issue en een `bugs/`-branch vanaf `develop`. De oplossing gaat via een gereviewde PR terug naar `develop` en wordt onderdeel van de volgende release. Voeg waar passend een regressietest toe die controleert dat de fout niet terugkomt.

Een hotfix is bedoeld voor een probleem dat niet kan wachten, bijvoorbeeld wanneer inloggen in de releasekandidaat niet werkt:

1. Maak een issue en een `hotfix/`-branch vanaf de versie op `release`.
2. Beperk de wijziging tot de noodzakelijke reparatie en test deze.
3. Open een PR naar `release`. Ook een hotfix krijgt review door een ander teamlid en moet de relevante controles doorstaan.
4. Werk na goedkeuring de releasekandidaat bij. Dit is geen productie-uitrol.
5. Open vervolgens een PR van `release` naar `develop`, zodat de reparatie ook in toekomstig werk aanwezig is. Los eventuele conflicten op en test opnieuw.
6. Verwijder de hotfixbranch pas nadat de reparatie op beide vaste branches aanwezig is.

De hotfix begint op `release`, zodat onvoltooide functionaliteit op `develop` niet onbedoeld wordt meegenomen in de reparatie van de releasekandidaat.

## Een release maken

Wanneer de geplande user stories op `develop` klaar en getest zijn, openen we een PR van `develop` naar `release`. Tijdens de eindcontrole voegen we geen nieuwe functionaliteit aan `develop` toe die buiten deze release valt. Anders zou die functionaliteit ook in de open release-PR terechtkomen.

Na een geslaagde build, tests, acceptatiecontrole en review wordt de PR gemerged naar `release`. Leg de gecontroleerde commit en de wijzigingen vast. Daarmee eindigt deze ontwikkelwerkwijze. Releasefixes gaan via een PR ook terug naar `develop`.

`master` is de uiteindelijke productiebranch. Staging, promotie naar `master`, productietags en productie-uitrol worden hier niet verder uitgewerkt.

## Pull requests en kwaliteit

- Rechtstreeks pushen naar `develop` en `release` is niet de werkwijze. Wijzigingen gaan via een pull request.
- Minimaal één ander teamlid beoordeelt en keurt de PR goed voordat deze wordt gemerged.
- De beschrijving vermeldt de user story, het issue, de wijziging en de uitgevoerde tests. Noteer ook wat nog niet getest kon worden.
- Verplichte CI-controles moeten slagen. Een mislukte build of test wordt eerst opgelost.
- Behoud bij merges tussen `develop` en `release` de gedeelde geschiedenis met een mergecommit; voorkom squashmerges tussen deze vaste branches.
- De bescherming van `develop` en `release` dwingt één review, de check `ci (printz-service)` en opgeloste reviewgesprekken af. Dit geldt ook voor beheerders.
- Een PR hoeft niet automatisch alle commits van de doelbranch in de bronbranch op te nemen. Zo kan `release` terug naar `develop` worden gemerged zonder onuitgebrachte functionaliteit op `release` te zetten. Als de doelbranch tijdens de review verandert, controleer de gecombineerde versie opnieuw en voer de CI opnieuw uit voordat je merget.

`develop` is de standaardbranch. Gebruik `Closes #123` in een PR naar `develop` om het bijbehorende issue na merge automatisch te sluiten. Een hotfix-PR naar `release` sluit het issue nog niet automatisch; sluit het pas na de terugmerge naar `develop` via de gekoppelde PR, of na controle handmatig.

## Koppeling met CI/CD

De bestaande workflow `.github/workflows/ci.yml` start bij iedere push en pull request. Er is geen branchfilter, dus nieuwe werkbranches, `develop` en `release` vallen onder dezelfde trigger. De matrix bevat `printz-service`; op de feature-branch van [#205](https://github.com/Immanuel-Cairo/gifts4u-control-tower/issues/205) (`WEBSETUP-US-01`) is ook `webshop-service` toegevoegd.

| Moment | Controles en resultaat |
| --- | --- |
| Push op een werkbranch en PR naar `develop` of `release` | Voor Printz: `npm ci`, `npm run lint`, `npm run build`, `npm test`. De check is `ci (printz-service)`. Voor Webshop op de `WEBSETUP-US-01`-branch: dezelfde stappen met de check `ci (webshop-service)`. |
| Merge naar `develop` of `release` | De push op de doelbranch start opnieuw dezelfde controles; na merge van #205 ook voor `webshop-service`. |
| Release-PR | De automatische controles plus een handmatige acceptatiecontrole en controle van release notes. Een groene check bewijst nog niet dat alle services werken. |
| Goedgekeurde commit op `release` | Eindpunt van deze werkwijze. De workflow publiceert momenteel geen buildartifact en voert geen deployment uit. |

Zie [CI/CD-pipeline](CI-CD-pipeline) voor het sequencediagram, verantwoordelijkheid bij mislukte builds en de resterende uitbreidingen naar andere services, integratietests en deployment.

## Overgang van de oude werkwijze

`master` is de uiteindelijke productiebranch. Nieuwe ontwikkeling gaat via werkbranches naar `develop` en vervolgens naar `release`. De werkwijze op deze pagina stopt daar; `master` is geen doel voor gewone ontwikkel-PR's.

De op 26 november openstaande PR's #74, #82, #83 en #87 zijn naar `develop` omgezet zonder wijzigingen aan hun inhoudelijke diff. Werkbranches die al bestonden, zoals `product/73-system-context` en `86-frontend-setup`, mogen hun oude naam behouden tot het werk is afgerond. Nieuwe branches volgen de namen op deze pagina. Het hernoemen van andermans actieve branch is dus niet nodig.

Werk je lokaal nog op `main` of `master`, commit dan eerst je eigen werk op een werkbranch. Haal daarna de remote branches op met `git fetch origin` en schakel naar een lokale `develop` die `origin/develop` volgt. Maak nieuwe taken vanaf de bijgewerkte `develop`; overschrijf geen ongecommit werk.
