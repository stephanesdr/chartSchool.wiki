``` go
Feature : Template creation
```
```go
   Scenario : User create correctly an Template
     As an registered User
     I want to create a new Template
     Because I want to have a support to teach
     When I click on "New template"
     And I enter the title and the description
     And I click on ok
     And I enter each steps with description
     Then my Template is created
     And I am redirected to this Template show
     And I can create a Course through this show
```