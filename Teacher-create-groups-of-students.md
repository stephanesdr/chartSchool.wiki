``` go
Feature : Create group of students
```
```go
   Scenario : Teacher create a group of students
     As an registered Teacher
     I want to create a group of Students
     Because I don't want to add students one-by-one
     Given I am on the dashboard
     And I click on "create a group of students"
     Then I can add students already registered by name
     And then I click on "create the group"
     And I am redirect to the list of groups
```
