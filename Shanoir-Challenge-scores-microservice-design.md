# The need
First, I assume the global data model issued from ontology will not change and that shanoir-ng will have the same functionalities (expandable study tree, ...)
Then, considering this : http://microservices.io/patterns/data/database-per-service.html , I assume that each micro-service database is independent and might has to call other micro-services.
After that I think I need to imagine the use cases of the score microservice to see clearly.

1. [PUT] The segPerf has ran and a xml result is ready to be created or overwrited if exist.
    *  We have the id of a dataset which is an output of the segmentation processing to be linked with the new score set => use as input parameter
    * We have a set of pairs ( metric label / value ) => use as input parameters
2. [GET] The shanoir front end application tries to render scores from a given processing
    * We can use a processing id as input
3. [GET] The shanoir front end application tries to render the final score board for a given challenge
    * A study id will be given as input parameter.
    * The result must be in any way a 3 dimensional matrix with float values defined by the tuple (subject, challenger, metric). Then the front end layer will be able to display it properly.
    * I see two solution :
        * The microservice will call other microservices to know which subject are available in the study and what are their score for this challenger, according we have called a microservice to know the challenger list ... -> lots of exchanges.
        * We store those informations to provide them as quickly as possible -> redundancy problems such as keeping the data synchronized
4. [GET] Download the score xls file
    * Same as 3.
5. [DELETE] The user deletes a score from the study tree view
    * We can have either the score id or the processing id as input
6. [PUT] The challenge is evolving and we must add a metric variable
    * Input : variable properties (name, behaviour when NaN, …)
7. [DELETE] The challenge is evolving and we delete a metric variable
    * Input : variable properties (name, behaviour when NaN, …)

So for now I see a dependency to dataset processings and possibly to study.

# Swagger Yaml

That leads to the following API Swagger definition in Yaml format : [Challenge Score Microservice Swagger](shanoir-ng/shanoir-ng-scores/ shanoir-ng-scores.yml)

# Data Model

This is what we have now :

Where nan, posInf and negInf contains configuration about what to do when displaying and calculate averages when a score is a NaN or an infinite.
In my opinion there is a weakness we didn’t see before. When there are several challenges (for instance MS and PET) we cannot know if a variable is specific to a challenge or another (it can be only one challenge per study). So I would propose to add a study attribute in the ScoreVariable class.
There are also bean classes :
* ScoreSaver : score web-service
* ChallengeScoreExporterBean : renders the xls
* …

[[images/classDiagram.png]]

# Database Design

It is difficult to manage our scores with a strong and shinning solution. We want to store objects containing an attribute list that can be remodeled at any time.
After many thoughts I think there is maybe a very clean solution, but probably much complicated and I don’t think we want to spend too much time on this. Also I went to see if NoSQL or other alternative databases could help us but from what I have read the flexibility of such solutions doesn’t fit with our need of delimiting a strict list of authorized metrics.
Furthermore, the microservice architecture allows us to improve the solution in the future if needed. So I recommend to stick with the database design we have now.

As I explained it earlier, I think we should stick to the present model and use a MySQL (or any SQL) database.

[[images/dbDiagram.png]]