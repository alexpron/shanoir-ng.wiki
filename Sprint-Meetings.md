# Planning Meeting, Protocol, 2019-05-15:
* Present: Yao, Julien, Michael
* Discussion on ZenHub, as project management tool, presented by Julien
* **Decision**: Start with ZenHub and see if it works for everybody
* **Decision**: Sprints of 4 weeks are better (Julien, Yao, Michael)
* Assignment of issues for the next sprint: see GitHub issues and Sprint #4 in ZenHub

* Sprint 2019/04: summary: **focus on integration of pull requests and finish smaller bugs
and specifications before starting development of Solr Search and StudyCards**

* Planning of next 2 meetings (SRM+SPM):
1. Sprint Review Meeting 13.06.2019, 10:00, invitation sent
2. Sprint Planning Meeting 14.06.2019, 10:00, invitation sent

# Review Meeting, Protocol, 2019-06-13:
* Present: Yao, Julien, Michael

**Presentation of Julien:**
* Demo of RabbitMQ implementation to handle new rights and roles in Shanoir-NG
* Example MS Datasets, findDatasetById - right: canSeeAll necessary
* Originally rights are in MS Studies, now to avoid heavy inter microservice communication
the informations are replicated into other microservices, that need the same info
* New jar has been introduced: shanoir-ng-study-rights, that is introduced into MS Datasets and MS Import
* MS Studies manages the rights and roles an user has on one study and is the master on this info
* Changes on these rights are populated with RabbitMQ to the other microservices (Fanout exchanges)
* StudyUserUpdateService
* Demo done with user interface of NG: right added and taken and access adapted according
* To finish: how does the frontend know of the rights changes, e.g. check after each login
or with each display of related entities (e.g. datasets) to avoid the display of buttons, where no rights exist

**Presentation of Yao:**
* see ZenHub for the tickets Yao has solved:
* Import (zip): json for startImportJob contains "service" object: to delete (if still remaining) #68
* Bug on import if user has no study #88
* Bug on import: subject and exam newly created are not selected automatically #114
* Bug on subject-study-list component: selectableList not refreshed after removing item #118
* Bug on users: Changing a role doesn't affect Keycloak #148
* Worked one week on the portal server security update
* Old PC problems and new PC installation

**Open points:**
* Integration of Aurelien (and Camille)
* Discussion on BIDS export -> Aurelien
* News on the Consortium Shanoir and its members