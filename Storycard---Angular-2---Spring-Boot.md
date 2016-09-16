Goals:

A) API gateway, based on Spring Boot: shanoir-ng-main contains Angular 2

B) have a login page in Angular 2 that calls Spring Security as in example AngularJS later

Description: we decided to use Angular 2 with TypeScript for shanoir-ng.
As the tutorial of Angular 2 is working with a running node.js/npm server,
which makes the deployment architecture of shanoir-ng even more complicated,
Angular 2 should be integrated into the Spring Boot .jar of shanoir-ng-main.

Solution proposal:

A) integrate Angular 2 into Spring Boot project and use Maven to compile .ts files
before, all Angular 2 resources are in /src/main/webapp of shanoir-ng-main
Please see:
http://stackoverflow.com/questions/35704973/how-to-configure-angular2-application-using-typescript-with-maven/37398298#37398298

B) configure spring security to call login page if user not logged in.

Questions:

Time frame:
* create login page on shanoir-ng-main project (3d)
* define maven goals to include js files into jar file (1d)
* configure spring security with Angular 2 (4d)
* tests (1d)