``` go
Feature : Course creation
```
```go
   Scenario : Teacher create correctly a Course
     As an registered Teacher
     I want to create a new Course
     Because I want to have a support to teach
     When I click on "My templates"
     And I click on a template
     And I click on "create a course with that template"
     And I enter dates
     And I click on "Ok"
     Then my Course is created
     And I see the Course in the sidebar with all my Courses 
```
