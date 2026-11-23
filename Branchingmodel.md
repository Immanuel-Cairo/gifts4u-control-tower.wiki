# Branchingmodel

Voor GIFTS-4-U Control Tower gebruiken we twee vaste branches: `develop` en `release`. Nieuwe functionaliteit, gewone bugfixes en spoedreparaties krijgen elk een eigen tijdelijke branch. Zo kunnen teamleden tegelijk werken en komen wijzigingen pas na controle in een gezamenlijke versie terecht.

Deze pagina beschrijft het gewenste model. De branches, branchbeveiliging en CI/CD-workflows moeten overeenkomstig dit model worden ingericht; deze documentatie stelt die instellingen niet automatisch in.

## Branches en naamgeving

| Branch | Doel | Aftakken van | Samenvoegen naar |
| --- | --- | --- | --- |
| `feature/us-naam` | Een user story (US) of een afgebakend onderdeel daarvan realiseren. | `develop` | `develop` |
| `bugs/korte-omschrijving` | Een fout herstellen die kan wachten op de volgende normale release. | `develop` | `develop` |
| `hotfix/korte-omschrijving` | Een urgent probleem in de uitgebrachte versie herstellen. | `release` | Eerst `release`, daarna ook `develop` |
| `develop` | Goedgekeurde wijzigingen samenbrengen en gezamenlijk testen. | Eenmalig vanuit de afgesproken startversie. | `release`, zodra een versie klaar is |
| `release` | De stabiele, goedgekeurde code bewaren waarvan versies worden uitgebracht. | Eenmalig vanuit de afgesproken stabiele startversie. | `develop`, wanneer releasefixes moeten worden teruggenomen |

`feature`, `bugs` en `hotfix` zijn voorvoegsels voor afzonderlijke werkbranches. We maken dus geen gedeelde branch met alleen de naam `bugs` of `hotfix`. `develop` en `release` zijn wel vaste branchnamen; we gebruiken geen `release/versienummer`-branches in dit model.

We schrijven namen in kleine letters, met koppeltekens en zonder spaties. De namen beginnen niet met `/`: de slash scheidt alleen het type en de beschrijving. Voorbeelden:

```text
feature/us-voorraad-bekijken
feature/us-12-voorraad-bekijken
bugs/onjuiste-voorraadstatus
hotfix/inloggen-onmogelijk
develop
release
```

Het nummer in een branchnaam is optioneel. De bijbehorende user story en het GitHub-issue worden altijd in de pull request vermeld. Is een user story te groot voor één overzichtelijke pull request, dan splitsen we deze in kleinere issues en branches, bijvoorbeeld `feature/us-12-voorraad-filteren`.

## Overzicht van de wijzigingen

```mermaid
flowchart LR
    D[develop] -->|Nieuwe user story| F[feature/us-naam]
    F -->|PR en review| D
    D -->|Gewone bug| B[bugs/omschrijving]
    B -->|PR en review| D
    D -->|Release-PR en controles| R[release]
    R -->|Urgent probleem| H[hotfix/omschrijving]
    H -->|PR en review| R
    R -->|Fix terugnemen via PR| D
    R -->|Tag en vrijgave| V[Uitgebrachte versie]
```

## Werken aan een user story

1. Kies een GitHub-issue dat aan de user story is gekoppeld. Controleer de acceptatiecriteria en spreek af wie het oppakt.
2. Haal de nieuwste versie van `develop` op en maak een featurebranch.
3. Voer de wijziging uit, maak kleine logische commits en test de acceptatiecriteria.
4. Push de branch en open een pull request met `develop` als doelbranch. Beschrijf de wijziging, het gekoppelde issue en hoe deze is getest.
5. Laat minimaal één ander teamlid de wijziging beoordelen. Los opmerkingen, mergeconflicten en mislukte controles op voordat de PR wordt gemerged.
6. Merge de goedgekeurde PR naar `develop`. Verwijder de tijdelijke branch wanneer het werk is afgerond en samengevoegd.

Voorbeeld, zodra `develop` bestaat en de lokale werkmap schoon is:

```bash
git switch develop
git pull --ff-only origin develop
git switch -c feature/us-voorraad-bekijken

# Voer wijzigingen uit en commit de relevante bestanden.
git push -u origin feature/us-voorraad-bekijken
```

## Gewone bugs en hotfixes

Een gewone fout krijgt een issue en een `bugs/`-branch vanaf `develop`. De oplossing gaat via een gereviewde PR terug naar `develop` en wordt onderdeel van de volgende release. Voeg waar passend een regressietest toe die controleert dat de fout niet terugkomt.

Een hotfix is bedoeld voor een probleem dat niet kan wachten, bijvoorbeeld wanneer gebruikers niet kunnen inloggen in de uitgebrachte versie:

1. Maak een issue en een `hotfix/`-branch vanaf de versie op `release`.
2. Beperk de wijziging tot de noodzakelijke reparatie en test deze.
3. Open een PR naar `release`. Ook een hotfix krijgt review door een ander teamlid en moet de relevante controles doorstaan.
4. Breng na goedkeuring een nieuwe patchversie uit, bijvoorbeeld `v1.0.1` na `v1.0.0`.
5. Open vervolgens een PR van `release` naar `develop`, zodat de reparatie ook in toekomstig werk aanwezig is. Los eventuele conflicten op en test opnieuw.
6. Verwijder de hotfixbranch pas nadat de reparatie op beide vaste branches aanwezig is.

De hotfix begint op `release`, zodat onvoltooide functionaliteit op `develop` niet onbedoeld wordt meegenomen in de spoedrelease.

## Een release maken

Wanneer de geplande user stories op `develop` klaar en getest zijn, openen we een PR van `develop` naar `release`. Tijdens de eindcontrole voegen we geen nieuwe functionaliteit aan `develop` toe die buiten deze release valt. Anders zou die functionaliteit ook in de open release-PR terechtkomen.

Na een geslaagde build, tests, acceptatiecontrole en review wordt de PR gemerged. We markeren de goedgekeurde commit op `release` met een versietag, bijvoorbeeld `v1.0.0`, en beschrijven de wijzigingen in de release notes. De uitrol gebruikt deze exacte versie. Een merge betekent dus niet op zichzelf dat de versie al is uitgerold.

We gebruiken `vMAJOR.MINOR.PATCH`: een major voor incompatibele wijzigingen, een minor voor compatibele nieuwe functionaliteit en een patch voor compatibele foutoplossingen. Tags maken eerdere versies terugvindbaar, terwijl `release` blijft bestaan voor volgende releases.

## Pull requests en kwaliteit

- Rechtstreeks pushen naar `develop` en `release` is niet de werkwijze. Wijzigingen gaan via een pull request.
- Minimaal één ander teamlid beoordeelt en keurt de PR goed voordat deze wordt gemerged.
- De beschrijving vermeldt de user story, het issue, de wijziging en de uitgevoerde tests. Noteer ook wat nog niet getest kon worden.
- Verplichte CI-controles moeten slagen. Een mislukte build of test wordt eerst opgelost.
- Behoud bij merges tussen `develop` en `release` de gedeelde geschiedenis met een mergecommit; voorkom squashmerges tussen deze vaste branches.
- Gebruik branchbeveiliging om reviews en geslaagde controles af te dwingen zodra deze controles zijn ingericht.

Let op de issue-afhandeling: GitHub verwerkt afsluitwoorden zoals `Closes #123` bij een merge naar de standaardbranch. Als `develop` niet de standaardbranch is, sluiten we het issue na controle handmatig of via daarvoor ingerichte automatisering. Controleer dus of het issue werkelijk is afgesloten.

## Koppeling met CI/CD

Voor ons branchingmodel spreken we de volgende CI/CD-inrichting af:

| Moment | Controles en resultaat |
| --- | --- |
| Push op een werkbranch en PR naar `develop` of `release` | Dependencies installeren, build uitvoeren, automatische tests en beschikbare codekwaliteitscontroles draaien. |
| Merge naar `develop` | De gecombineerde code opnieuw bouwen en integratietests uitvoeren; eventueel beschikbaar maken in een testomgeving. |
| Release-PR | De volledige kandidaatversie controleren, inclusief acceptatiecriteria en release notes. |
| Goedgekeurde versietag op `release` | Een herleidbaar buildartifact maken en de uitrol naar de afgesproken omgeving uitvoeren na de vereiste vrijgave. |

Dit zijn afspraken voor de inrichting, geen bevestiging dat deze pipeline al bestaat. De concrete workflow en deploymentomgeving worden apart vastgelegd.

## Aansluiting op de bestaande repository

De bestaande projectdocumentatie noemt nog `main` als mergebranch en gebruikt onder meer `fix/` als voorvoegsel. Voor invoering van dit model moeten die afspraken worden afgestemd op `develop`, `release` en `bugs/`. Maak de twee vaste branches vanuit een gecontroleerde startversie en werk ook de PR-doelbranch, Definition of Done, branchbeveiliging en CI-triggers bij. Deze pagina wijzigt of verwijdert bestaande branches niet.
