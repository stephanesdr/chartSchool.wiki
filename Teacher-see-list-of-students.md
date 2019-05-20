``` go
Feature : Student list
```
``` go
   Scenario : Teacher see list of Students while in a Course
     As an registered Teacher
     I want to see my list of Students
     Because I want to see who is in my Course
     Given I am on my Course page
     When I click on "see attendees"
     Then I can see who attend my Course
     And I see who is logged in or not
```  
``` go
   Scenario : Teacher see list of Students
     As an registered Teacher
     I want to see my list of Students
     Because I want to see profile off one off them
     Given I am on my dashboard
     When I click on "Student list"
     Then I can the see list
```  
``` go
   Scenario : Teacher see list of Groups
     As an registered Teacher
     I want to see my list of Groups of Students
     Because I want to add or delete one from the Group
     Given I am on my dashboard
     When I click on "Group list"
     Then I can see the list
     And I can go to Group page
```  