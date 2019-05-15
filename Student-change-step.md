``` go
Feature : change step
```
```go
   Scenario : Student change his step
     As an registered student
     I want to update my step
     Because I want to tell that I have finished one step
     Given I am on the page of a class I am a part of
     And I click on the checkbox next to a step
     Then it update the fact I have finished this step
     And the percentage of my progress bar increase
     And the percentage of people who have finished the individual step change
```