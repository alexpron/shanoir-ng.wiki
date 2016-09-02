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

That leads to the following API Swagger definition in Yaml format : [Challenge Score Microservice Swagger](https://github.com/fli-iam/shanoir-ng/blob/master/shanoir-ng-scores/%20shanoir-ng-scores.yml)
Let's see what interactions with other microservices we will have for each endpoint.

## Output format

Here is a possible exemple of the json output for the score overview request : 

<pre>/** CHALLENGE SCORE MICROSERVICE RETURN EXAMPLE
 *
 * This is an example of return for the endpoint GET /scores/{studyId}.
 * Here, there are :
 *     - 2 metrics           (Dice, Jaccard)
 *     - 2 challengers       (Julien LOUIS, Michael KAIN)
 *     - 3 subjects          (Patient1, Patient2, Patient3)
 */

{
	[
		{
			"metricName": "Dice",
			"challengers": [
				{
					"challengerName": "Julien LOUIS",
					"subjects": [
						{
							"subjectName": "Patient1",
							0.84571
						},
						{
							"subjectName": "Patient2",
							0.75512
						},
						{
							"subjectName": "Patient3",
							0.71452
						}
					]
				},
				{
					"challengerName": "Michael KAIN",
					"subjects": [
						{
							"subjectName": "Patient1",
							0.95471
						},
						{
							"subjectName": "Patient2",
							0.75457
						},
						{
							"subjectName": "Patient3",
							0.65478
						}
					]
				}
			]
		},
		{
			"metricName": "Jaccard",
			"challengers": [
				{
					"challengerName": "Julien LOUIS",
					"subjects": [
						{
							"subjectName": "Patient1",
							0.45789
						},
						{
							"subjectName": "Patient2",
							0.75512
						},
						{
							"subjectName": "Patient3",
							0.98745
						}
					]
				},
				{
					"challengerName": "Michael KAIN",
					"subjects": [
						{
							"subjectName": "Patient1",
							0.95994
						},
						{
							"subjectName": "Patient2",
							0.87988
						},
						{
							"subjectName": "Patient3",
							0.0
						}
					]
				}
			]
		}
	]
}</pre>

## Interactions with other microservices

**/score/{processingId} [PUT]** : No interaction, just save the processing id in our local database

**/score/{processingId} [GET]** : No interaction, we know processing ids so we can fetch scores from one processing id

**/scores/{studyId} [GET]** : For each score we have to know the study, the challenger and the subject. Those are linked to the processing. 
* 1st solution : Since we know the study id, we probably want to ask the **study microservice** which processings it contains, and for each processing what is the owner (challenger) and what is the subject linked. But a study contains many processings and a few are relevant here. So the study microservice may fetch only "private" processings (thoses with a owner) and this is probably what we do now. But it implies a very specific endpoint like "**findPrivateProcessingsByStudyId**". This is **one call and a big response** but the study microservice may have to call the processings microservice for every processing in the study !
[[images/solution1.png]]
* 2nd solution : If we do link each score metric with a study (as proposed earlier) we could know which processings are concerned by our study. Because in our microservice every score has a processing and a metric, so every score has a processing and a study, so let's look at the score list for a given study and deduce the distinct processings involved. Then we can ask the **processing microservice** **many times** ( 13 metrics * 15 challengers * 50 subjects = **9750 processings for MSSEG** ) to know owner and subject.
[[images/solution2.png]]
* 3rd solution : If we want to reduce the exchanges number, the only solution I see is to store challengers and subjects in our microservice (with names), but this is data redundancy.
* 4th solution : The 3 previous solutions all assume that we want to return a 3 dimentional array that the template engine (freemarker, jsp, ...) will loop over to build the html table : 1st loop over metrics and open a `<table>` tag, then loop over challengers and open a `<tr>` tag, finally loop over subjects and open a `<td>` tag. But we also can let the template engine call one by one eache score value it needs, providing study, challenger, metric and subject. That also means the template engine would need metric list, challenger list and subject list to do its loops
[[images/solution4.png]]
* 5th solution : Finally I may have a solution for limiting the number of transactions. All we want is the name and id of the owner and the subject for a list of processings. So let's send a list of those processing ids and wiat for an object that would contains all the data, completed :
[[images.solution5.png]]

**/scores/xls/{studyId} [GET]** : Same as /scores/{studyId} [GET]

**/metrics [GET]** : No interaction, we have all data locally

**/metrics [PUT]** : No interaction, we store all data locally

**/metrics [DELETE]** : No interaction, we store all data locally

# Data Model

This is what we have now :

Where nan, posInf and negInf contains configuration about what to do when displaying and calculate averages when a score is a NaN or an infinite.
In my opinion there is a weakness we didn’t see before. When there are several challenges (for instance MS and PET) we cannot know if a variable is specific to a challenge or another (it can be only one challenge per study). So I would propose to add a study attribute in the ScoreVariable class.

[[images/classDiagram.png]]

## Java changes

* `org.shanoir.core.model.processing.score.ProcessingScoreValue` : Main model, remains

* `org.shanoir.core.model.processing.score.ProcessingScoreVariable` : Main model, remains

* `org.shanoir.toolkit.importChallengeScore.ImportChallengeScore` : ShanoirTK command line, will either disappear or change a lot because of the new architecture (we will no longer use SOAP web-services, will we?)

* `DatasetProcessingHome` and `IDatasetProcessingHome` : We will not need for the method `public void removeScore(DatasetProcessing processing)` anymore. To be deleted.

* `IProcessingScoreValueHome` and `ProcessingScoreValueHome` : To be deleted

* `org.shanoir.core.action.lists.ChallengeScoreVariableList` : To be deleted

* `org.shanoir.core.model.processing.DatasetProcessing` : Will probably not keep scores as a class attribute anymore

* `org.shanoir.presentation.subject.ProcessingScoreTreeNode` : To be deleted

* `org.shanoir.presentation.subject.ProcessingScoreValueTreeNode` : To be deleted

* `org.shanoir.webservices.impl.importer.ScoreSaver` and `org.shanoir.webservices.interfaces.importer.IScoreSaver` : To be deleted, but the code can probably transfered to the corresponding REST request

* `org.shanoir.core.action.bean.ChallengeScoreExporterBean` : Creates the xls file, remains

* `org.shanoir.util.ScoreTriplet` : Utility class, may remain

# Database Design

It is difficult to manage our scores with a strong and shinning solution. We want to store objects containing an attribute list that can be remodeled at any time.
After many thoughts I think there is maybe a very clean solution, but probably much complicated and I don’t think we want to spend too much time on this. Also I went to see if NoSQL or other alternative databases could help us but from what I have read the flexibility of such solutions doesn’t fit with our need of delimiting a strict list of authorized metrics.
Furthermore, the microservice architecture allows us to improve the solution in the future if needed. So I recommend to stick with the database design we have now.

As I explained it earlier, I think we should stick to the present model and use a MySQL (or any SQL) database.

[[images/dbDiagram.png]]