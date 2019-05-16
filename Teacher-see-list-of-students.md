``` go
Feature : Student list
```
``` go
   Scenario : Teacher see list of student
     As an registered teacher
     I want to see my list of student
     Because I want to see who is in my course
     Given I am on my course page
     When I click on "see attendees"
     Then I can see who attend my class
     And I see who is logged in or not
```  