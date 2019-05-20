``` go
Feature : Group creation
```
```go
   Scenario : Teacher create a Group of Students
     As an registered Teacher
     I want to create a new Group
     Because I want don't want to add Students one by one
     When I click on « New group »
     And I fullfill the field with the name and the description of the Group
     And I click « Create »
     Then my Group is created
```
```go
   Scenario : Teacher add or delete Students to/from a Group
     As an registered Teacher
     I want to manage a group of students
     Given I am on a group page
     I can see the list of registered students
     Then I can add or delete a student from the group
     And I see « Student has been added/removed »
```
