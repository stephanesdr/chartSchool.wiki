``` go
Feature : Course consulting
```
```go
   Scenario : Student consult its courses
     As a registered student
     I want to consult my courses
     Because I want to see information
     When I click on « Courses » button on the sidebar
     Then I see all card of courses with necessary information
```

```go
   Scenario : Student consult its courses but he has no course
     As a registered student
     I want to consult my courses
     But I have no course validated
     Then I can see the inviting links to courses from teachers if there is
```