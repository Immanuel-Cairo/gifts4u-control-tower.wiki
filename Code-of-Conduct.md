# Code of Conduct and Team Agreement

Use this template to discuss how the team wants to work together. Fill in the agreement fields together. Until the team has discussed and approved them, the fields below are proposals to complete, not agreed rules.

## Days we work together at school

Use the weekly table to record which days the team plans to work together at school and any agreed details.

| Day | Work together at school? | Planned time | Notes |
|---|---|---|---|
| Monday | Ja | 10:00 -14:00 | Op school, boek een projectruimte of JRCZRC201 |
| Tuesday | Ja | 10:00 - 14:00 | Op school, boek een projectruimte of JRCZRC201 |
| Wednesday | Nee | - | Thuis/op school, wat je fijner vindt |
| Thursday | Nee | - | Thuis/op school, wat je fijner vindt |
| Friday | Nee | - | Thuis/op school, wat je fijner vindt |

## Expected attendance and punctuality

Agree what the team expects for attendance and punctuality, and how members should notify the group about lateness or absence.

**Team agreement:** 2 dagen per week op school, absentie melden via discord. De dagen dat er thuis wordt gewerkt moet je wel duidelijk wezen met wat je doet.

## Focus during school hours

Decide how the team will stay focused during agreed school hours. Discuss expectations about messing around, gaming, and unrelated activities.

**Team agreement:** we zullen vooral wanneer we op school zijn de taken bespreken, verdelen, reflecteren op de gemaakte taken. Dit team is best goed gefocust op de taken die elk individu krijgen dus we zullen niet veel problemen krijgen met "messing around", als dit wel het geval is zullen we dit als team bespreken.
## Testing and code quality

Agree what checks, testing, review, and code-quality practices the team expects before work is shared or marked complete.

**Team agreement:** We verwachten van elkaar dat wanneer code, een design of iets is gedaan dat dit ook eerlijk en goed wordt uitgevoerd. Een PR die wordt neergezet wordt goed nagekeken door 1 student. Wanneer er wordt getest moet dit ook gedaan worden door een ander student/collega. Code moet nagekeken worden ook wanneer dit is gedaan met AI.

## Communication and response times

Agree which channels to use, what information to include in updates, and the expected response time for messages.

**Team agreement:** we gebruiken discord, github, en private DM's als iemand gewoon iemand wilt messagen. Discord hebben we allemaal en dit gebruiken we.

## Git workflow

Agree how the team will use Git and GitHub. Complete each field with the team's own rule.

- **Branch naming:** Kleine letters met koppeltekens: `feature/us-naam`, `bugs/korte-omschrijving` of `hotfix/korte-omschrijving`. De vaste branches zijn `develop`, `release` en `master`. Ook productdocumenten krijgen een eigen issue en werkbranch. Zie het [branchingmodel](Branchingmodel) voor voorbeelden en de overgangsafspraak voor bestaande branchnamen.
- **Commit messages:** Korte, duidelijke beschrijving in de gebiedende wijs of als korte zin, over wat er is veranderd. Voorbeeld: Voeg reorder point toe aan voorraadservice. Eén logische wijziging per commit.
- **Pull request process:** Geen directe pushes naar `develop`, `release` of `master`. Feature- en bug-PR's gaan naar `develop`. De releaseroute is `develop` → `release` → stagingserver → acceptatie en goedkeuring → PR naar `master` → productie. Productie gebruikt dezelfde geteste versie als staging; een wijziging vereist nieuwe acceptatie. Hotfixes beginnen op de uitgerolde versie op `master`, worden afzonderlijk op staging getest en gaan na goedkeuring via een PR terug naar `master`; daarna volgen PR's naar `release` en `develop`. Vermeld taak, controles en het issue in de PR. `develop` blijft de standaardbranch: `Closes #<issue>` sluit het issue bij merge naar `develop`, niet bij een PR alleen naar `release` of `master`.
- **Review before merge:** Minstens 1 ander teamlid kijkt de PR na (ook als de code met AI is gemaakt) en keurt goed voordat er gemerged wordt. Daarnaast moet de verplichte check `ci (printz-service)` slagen en moeten reviewgesprekken zijn opgelost. Branchbeveiliging dwingt dit op `develop` en `release` af, ook voor beheerders. Voor productie moeten dezelfde bescherming op `master` en een verplichte staginggoedkeuring vóór gebruik worden ingericht; deployments zijn nog niet geïmplementeerd. Nieuwe commits vereisen opnieuw goedkeuring. Zie [CI/CD-pipeline](CI-CD-pipeline) voor de huidige dekking en afhandeling van fouten.

## Dividing work fairly

Agree how work will be shared, how availability and workload will be considered, and how the team will review the distribution.

**Team agreement:** Taken worden op school (maandag en dinsdag) besproken en verdeeld, op basis van ieders rol, kennis en beschikbaarheid. Iedereen kan zelf aangeven wat hij of zij wil oppakken. Elke taak heeft een eigenaar en een afgesproken moment. Aan het begin van elke sprint bekijken we of de verdeling nog eerlijk is, en bij het sprint report kijken we terug en passen we aan waar nodig. Heeft iemand het te druk of te weinig te doen, dan meldt diegene dat in Discord.

## Helping teammates when blocked

Agree how a team member should ask for help and how others can respond when someone is blocked.

**Team agreement:** Wie vastzit meldt dat zo snel mogelijk in Discord, met wat je probeert, wat er misgaat en wat je nodig hebt. Je wacht niet te lang voordat je het zegt. Teamgenoten reageren zo snel als ze kunnen en helpen, bijvoorbeeld door mee te kijken of samen te werken op school. Komen we er als team niet uit, dan vragen we het aan de coach in de coachingssessie.

## Meeting attendance

Agree which meetings require attendance, how apologies should be communicated, and how absent members can catch up.

**Team agreement:** Aanwezigheid is verwacht bij de wekelijkse momenten: de demo aan de klant op maandag, de coachingssessie op dinsdag, IT Studio op donderdag en de teamdagen op school (maandag en dinsdag). Kun je niet komen, dan meld je dat vooraf in Discord. Wie er niet bij was, leest de notulen of afspraken in Discord/GitHub en overlegt zo nodig met een teamgenoot om bij te komen.

## Missed deadlines

Agree how the team will raise a risk to a deadline, discuss its impact, and decide what to do next. Do not add penalties unless the team explicitly agrees on them.

**Team agreement:** Zie je dat een deadline in gevaar komt, dan meld je dat zo vroeg mogelijk in Discord. Daarna bespreken we samen wat de impact is op de sprint (bijvoorbeeld op de release of het sprint report), en besluiten we wat we doen: taken herverdelen, de scope aanpassen of hulp vragen. Het gaat om oplossen, niet om schuld. Er zijn geen straffen afgesproken.

## Handling conflicts

Agree how the team will raise and discuss disagreements respectfully and how unresolved issues will be handled.

**Team agreement:** We bespreken meningsverschillen eerst direct en respectvol met de betrokkenen, en gaan uit van wat er aan de hand is, niet van de persoon. Lukt dat niet, dan bespreken we het met het hele team. Komen we er dan nog niet uit, dan vragen we de coach om te helpen.

## Definition of Done

Agree the checks that work must pass before the team considers a task complete. Add or remove checklist items together.

- [ ] Het werk doet wat de requirement en de acceptance criteria vragen
- [ ] Het is getest door iemand anders dan de maker
- [ ] De PR is nagekeken en goedgekeurd door minstens 1 teamlid (ook bij AI-code)
- [ ] De wijziging is via de juiste PR-route opgenomen in `develop` en werkt daar nog steeds; een hotfix is op staging getest, na goedkeuring via `master` uitgerold en teruggebracht naar `release` en `develop`
- [ ] Documentatie of het design document is bijgewerkt waar nodig, en het is zichtbaar voor de demo of het sprint repor

## Agreement approval

Each team member can record approval and the date after reviewing the completed agreement.

De Git-workflow is op 26 november 2026 aangepast aan het ingerichte branchingmodel. Eerdere akkoordregistraties hieronder zijn geen nieuwe goedkeuring van deze wijziging.

| Team member name | Approval or signature | Date |
|---|---|---|
| Joey | Joey | 10-11-26 |
| [To be filled in] | [To be filled in] | [To be filled in] |
| [To be filled in] | [To be filled in] | [To be filled in] |
| [To be filled in] | [To be filled in] | [To be filled in] |
| [To be filled in] | [To be filled in] | [To be filled in] |
