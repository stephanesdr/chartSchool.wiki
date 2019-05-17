``` go
Feature : Teacher list
```
``` go
   Scenario : Student see list of teachers
     As an registered student
     I want to see my list of teacher that invited me on courses
     Because I want to see when are my courses
     Given I had been invited on courses by teachers
     Then I can see information on teachers
     And when I click on teacher card
     Then I see the courses I've been invited by this teacher 
```  