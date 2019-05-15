``` go
Feature : Class creation
```
```go
   Scenario : Teacher create correctly a class
     As an registered teacher
     I want to create a new class
     Because I want to have a support to teach
     When I click on « New Class »
     And I fullfill the field with the name and the description of the class
     And I fullfill the field with the name and the description of each steps
     And I click « Create »
     Then my class is created
     And I see the class in the sidebar with all my classes 
```
```go
   Scenario : Teacher create incorrectly a class
     As an registered teacher
     I want to create a new class
     Because I want to have a support to teach
     When I click on « New Class »
     And I forget to enter information in some fields
     And I click « Create »
     Then my class is not creator
     And I see « You’re class failed to be created" 
```
