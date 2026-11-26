# GIFTS-4-U Control Tower

Welkom bij de projectwiki. Hier staan het branchingmodel en de documenten voor de planning en samenwerking van het team. Nog lege velden worden samen met het team ingevuld; ze zijn geen vastgestelde afspraken.

## Documenten

| Pagina | Inhoud |
| --- | --- |
| [Branchingmodel](Branchingmodel) | Werken met `feature/us-naam`, `bugs/`, `hotfix/`, `develop`, `release` en `master`: via staging en acceptatie naar productie. |
| [CI/CD-pipeline](CI-CD-pipeline) | Huidige automatische controles, pipeline-sequencediagram, foutafhandeling en nog te realiseren deployment. |
| [Project Overview](Project-Overview) | Projectachtergrond, doel, scope, resultaten, technologiekeuzes en risico's. |
| [Code of Conduct](Code-of-Conduct) | Teamafspraken over samenwerken, aanwezigheid, kwaliteit, communicatie en reviews. |
| [Requirements](Requirements) | Functionele eisen per service, niet-functionele eisen en integratie-eisen. |
| [Sprint Planning](Sprint-Planning) | Planning van drie sprints, taakverdeling, capaciteit, reviews en retrospectives. |
| [Team Roles](Team-Roles) | Teamleden, verantwoordelijkheden, taken en beschikbaarheid. |

Sinds 26 november 2026 is `develop` de standaardbranch en zijn `develop` en `release` beschermd met verplichte review en CI. De teamafspraken zijn hierop afgestemd. De wiki bevat de projectdocumentatie; analyse- en ontwerpdeliverables blijven in `products/` en de implementatie in `code/`. Het model is aangevuld met `release` → stagingserver → goedkeuring → `master` → productie. Deployments en de bijbehorende productiebeveiliging moeten nog worden ingericht. De README-wijziging staat in [PR #89](https://github.com/Immanuel-Cairo/gifts4u-control-tower/pull/89).
