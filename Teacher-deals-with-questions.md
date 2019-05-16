``` go
Feature : Teacher questions interaction
```
```go
   Scenario : Teacher delete a question
     As an registered teacher
     I want to delete a question
     Because it isn't relevant to the class
     When I click on delete
     Then the question is deleted
     And it disappear from the question list for me and my students
```
```go
   Scenario : Teacher validate a question
     As an registered teacher
     I want to validate a question
     Because it has been answered
     When I click on validate
     Then the question is validated
     And it disappear from the main column and for my students
     And it appear in a column for validated questions 
```
