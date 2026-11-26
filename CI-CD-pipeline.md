# CI/CD-pipeline

## Huidige inrichting

De repository gebruikt [GitHub Actions](https://github.com/Immanuel-Cairo/gifts4u-control-tower/actions) met de workflow [`.github/workflows/ci.yml`](https://github.com/Immanuel-Cairo/gifts4u-control-tower/blob/develop/.github/workflows/ci.yml). Deze pagina beschrijft de inrichting op 26 november 2026.

`develop` is de standaardbranch voor integratie. `release` levert de kandidaat voor de stagingserver; na acceptatie en goedkeuring gaat deze via een PR naar `master` voor productie. Staging is een omgeving, geen extra branch. Deze deploymentroute moet nog worden ingericht. De volledige PR-route staat in het [branchingmodel](Branchingmodel).

| Onderdeel | Ingericht gedrag |
| --- | --- |
| Trigger | Iedere `push` en iedere standaard `pull_request`-trigger van de workflow; er zijn geen branch- of padfilters. |
| Runner | `ubuntu-latest`, met Node.js 24. |
| Service | De matrix bevat momenteel alleen `printz-service`. |
| Werkmap | `code/backend/printz-service`. |
| Stappen | Checkout, Node instellen, `npm ci`, `npm run lint`, `npm run build`, `npm test`. Een mislukte stap blokkeert de daaropvolgende normale stappen. |
| Configuratie | `DATABASE_URL=file:/tmp/ci.sqlite` wordt als job-omgevingsvariabele doorgegeven. Het is een tijdelijke CI-database, geen productieverbinding. |
| Verplichte PR-check | `ci (printz-service)` moet slagen voor merges naar `develop` en `release`. |
| Review | Minimaal één ander teamlid moet goedkeuren; reviewgesprekken moeten opgelost zijn. Nieuwe commits maken eerdere goedkeuringen ongeldig. |
| Na merge | De push op de doelbranch start opnieuw dezelfde controles. |

De [geslaagde run voor startcommit `733aaf4`](https://github.com/Immanuel-Cairo/gifts4u-control-tower/actions/runs/45256809020) onderbouwt dat deze controles op de technische startversie werken. Dit bewijst geen werkende volledige keten of productie-uitrol.

## UML-sequencediagram van de huidige CI

![Sequencediagram: developer pusht, GitHub Actions bouwt en test Printz, fouten blokkeren merge, reviewer keurt goed en de doelbranch wordt opnieuw gecontroleerd.](https://raw.githubusercontent.com/wiki/Immanuel-Cairo/gifts4u-control-tower/assets/ci-cd-pipeline.svg)

De bewerkbare [PlantUML-bron](https://raw.githubusercontent.com/wiki/Immanuel-Cairo/gifts4u-control-tower/assets/ci-cd-pipeline.puml) staat bij de afbeelding. De workflow kan zowel een pushrun als een PR-run starten; het diagram toont de logische controlecyclus van één wijziging.

## Wat gebeurt er bij een fout?

1. GitHub Actions markeert de run als mislukt. De PR toont de mislukte verplichte check, met de stap en logs onder **Checks**. De merge naar een beschermde branch wordt geblokkeerd.
2. De PR-eigenaar is verantwoordelijk voor het controleren van de uitslag, het lezen van de logs en het oplossen van de oorzaak. Een reviewer controleert de uitslag vóór goedkeuring en merge.
3. De eigenaar pusht een gerichte correctie op dezelfde werkbranch. De workflow start opnieuw; door de nieuwe commit is ook opnieuw goedkeuring nodig.
4. Bij een tijdelijke infrastructuurfout kan de eigenaar via Actions **Re-run failed jobs** gebruiken. Een codefout wordt eerst hersteld; opnieuw uitvoeren is geen vervanging voor een oplossing.
5. Mislukt de nieuwe run op `develop` na een merge, dan wordt de betreffende versie niet verder gepromoveerd naar `release`. De verantwoordelijke behandelt de fout via een bug-PR. Een urgent probleem in een al uitgebrachte versie volgt de hotfixroute.

De automatische melding in **Checks/Actions** is aanwezig. Elk teamlid stelt in de eigen GitHub-notificatievoorkeuren in of het daarnaast e-mail- of webmeldingen voor workflowruns wil ontvangen. Persoonlijke e-mailinstellingen zijn niet centraal aangepast of geverifieerd. Spreek bij de teamreview af dat de PR-eigenaar de uitslag daadwerkelijk opvolgt.

## Samenvoegen en vrijgeven

Branchbeveiliging vereist een groene check en een review, ook voor beheerders. Force-push en verwijderen van `develop` en `release` zijn geblokkeerd. De optie die verplicht dat de bronbranch steeds alle commits van de doelbranch bevat, staat uit: een terugmerge van `release` naar `develop` mag geen onuitgebrachte code naar `release` dwingen. Als de doelbranch verandert, controleert de reviewer opnieuw de gecombineerde wijziging en laat de checks opnieuw uitvoeren vóór merge.

De afgesproken releaseroute is:

1. PR `develop` → `release`, met CI en teamreview.
2. De vastgelegde releasecommit en het bijbehorende artifact uitrollen naar de **stagingserver**.
3. Acceptatie-, integratie- en regressietests op staging; resultaten en goedkeuring vastleggen. Bevries de kandidaat tijdens acceptatie en promotie. Een wijziging vereist opnieuw uitrollen en testen.
4. Pas na staginggoedkeuring een PR `release` → `master` mergen. Controleer dat de gecombineerde inhoud nog overeenkomt met de geteste kandidaat; zo niet, test opnieuw op staging.
5. De goedgekeurde productiecommit op `master` taggen en **dezelfde geteste versie** naar de productieserver uitrollen. Leg releasecommit, productiecommit, artifact en deploymentresultaat vast en controleer de toepassing na uitrol.

Gebruik mergecommits tussen de vaste branches. Een merge of versietag is geen bewijs van een geslaagde deployment. De definitieve productietag staat op `master`.

Een productiehotfix begint op de daadwerkelijk uitgerolde versie op `master`, krijgt een afzonderlijke stagingtest en teamgoedkeuring, en gaat via een PR terug naar `master`. Daarna gaat de reparatie via PR's terug naar `release` en `develop`. Zo wordt een niet-goedgekeurde releasekandidaat niet automatisch meegenomen. Zie [Branchingmodel](Branchingmodel) voor de volledige route.

### Bij een fout tijdens staging of productie

- Mislukte stagingtests of een stagingdeployment blokkeren promotie naar `master`. Herstel via een PR en test de nieuwe kandidaat opnieuw.
- Bij een mislukte productie-uitrol blijft de vorige werkende versie actief waar mogelijk; herstel anders de vorige vastgelegde versie en controleer die. Registreer welke versie werkelijk draait en los de oorzaak op via de hotfixroute.
- Na een rollback is de top van `master` niet vanzelf gelijk aan de uitgerolde versie. Gebruik het deploymentrecord als basis voor herstel; force-push de historie niet terug.

## Nog niet ingericht

- De matrix controleert nog niet DHL, frontend of alle overige services.
- Er is geen aparte teststap die de volledige samenwerking tussen services bewijst.
- De workflow publiceert geen buildartifact of containerimage en voert geen staging- of productiedeployment uit.
- De productieroute vereist bescherming van `master` met review, CI en blokkering van force-push/verwijderen, plus een afdwingbare staginggoedkeuring. Deze documentatiewijziging configureert of verifieert die bescherming niet.
- Staging- en productieomgevingen, servertoegang, secrets, artifactpromotie, deploymentregistratie, controle na uitrol en rollback moeten nog worden ingericht. Er zijn geen servergegevens vastgelegd waarmee deze documentatiewijziging een deployment kan uitvoeren.
- Een Dockerfile in de repository betekent op zichzelf niet dat de pipeline een container bouwt of uitrolt.

Deze uitbreidingen krijgen eigen issues en PR's. Tot die tijd wordt een groene Printz-check niet gepresenteerd als bewijs dat alle services of een uitrol werken.
