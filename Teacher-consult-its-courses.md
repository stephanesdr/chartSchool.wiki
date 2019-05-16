``` go
Feature : Course consulting
```
```go
   Scenario : Teacher consult its courses
     As an registered teacher
     I want to consult my courses
     Because I want to modify one
     When I click on « Courses » button on the sidebar
     Then I see all card of courses with necessary informations
     And I can go to create one course
```

```go
   Scenario : Teacher consult its courses but he has no course created
     As an registered teacher
     I want to consult my courses
     But I have no course created
     Then I can go to create one course
```