``` go
Feature : Course show
```
```go
   Scenario : Student see a course
     As an registered student
     I want to see a course
     Because I want to participate in it
     Given I have been invited to courses
     And I click on the name of a class in my side bar
     Then I am redirected to the course dashboard
```
```go
   Scenario : Teacher see a course
     As an registered student
     I want to see a course
     Because I want to participate in it
     Given I have created courses
     And I click on the name of a class in my side bar
     Then I am redirected to the course dashboard
```