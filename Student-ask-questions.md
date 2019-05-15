``` go
Feature : ask questions
```
```go
   Scenario : Student ask a question
     As an registered student
     I want to ask questions
     Because I want my teacher to answer them
     Given I have on a class page of a course I am a part of
     And I write my question on the question field
     And I click on "Ask"
     Then the question is created
     And it appear on everyone dashboard
```