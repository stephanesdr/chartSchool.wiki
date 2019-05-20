``` go
Feature : Course creation
```
```go
   Scenario : Teacher create correctly a Course
     As an registered Teacher
     I want to create a new Course
     Because I want to have a support to teach
     When I click on « New course »
     And I fullfill the field with the name and the description of the Course
     And I fullfill the field with the name and the description of each Steps
     And I click « Create »
     Then my Course is created
     And I see the Course in the sidebar with all my classes 
```
```go
   Scenario : Teacher create incorrectly a Course
     As an registered Teacher
     I want to create a new Course
     Because I want to have a support to teach
     When I click on « New course »
     And I forget to enter information in some fields
     And I click « Create »
     Then my Course is not creator
     And I see « You’re course failed to be created" 
```
