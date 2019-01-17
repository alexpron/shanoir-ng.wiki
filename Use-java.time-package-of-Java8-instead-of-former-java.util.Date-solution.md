Date and time part is used everywhere in our project. It's important and recommended to  

A new package java.time came out since the release of Java 8. This package contains classes as LocalDate, LocalTime, LocalDateTime, ZonedDateTime and Instance which are aiming to replace the former package java.util.Date. Please find the javadoc of the new package [here](https://docs.oracle.com/javase/8/docs/api/java/time/package-summary.html). 

Here is a table that shows quickly the differences between each Date and Time solution, in DB, in Java classes, in Json sent between the front and the back end and in Javascript which is used to display the Date in the front end.

|            | date       | date + time + timezone  | date + time            | former solution |
|------------|------------|-------------------------|------------------------|-----------------|
| MYSQL      | DATE       | TIMESTAMP               | TIMESTAMP              | ~~TIMESTAMP~~   | 
| JAVA       | LocalDate  | ZonedDateTime           | LocalDateTime          | ~~Date~~        |
| Json       | yyyy-MM-dd | yyy-MM-ddT00:00:00+01:00| yyy-MM-ddT00:00:00     | ~~timestamp (int)~~    |
| Javascript | Date       | Date                    | Date                   | ~~Date~~        |

Why replace the former solution?
Date is sent in the json files as an instant in time (timestamp), which is not readable.  The timestamp doesn't have a time zone, neither a format or a calendar system.
