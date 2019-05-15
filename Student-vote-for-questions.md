``` go
Feature : Vote For Questions
```
```go
   Scenario : Student vote for a question
     As an registered student
     I want to vote for a question
     Because I want the answer too
     Given I have on a class page of a course I am a part of
     And I click on the upvote button
     Then the vote in registered
     And it the number of upvote increase
     And the question appear in a higher position
```