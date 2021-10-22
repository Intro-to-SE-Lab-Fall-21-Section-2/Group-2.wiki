# Test Case 1: Check results from entering valid User Id & Password
**1.Test Steps**<br><br>
Input Test123 into username field after successfully adding new user/password combination <br><br>
Input Password into password field after successfully adding new user/password combination  <br><br> 
**2.Test Data**<br><br>
User: Test123<br><br>
Password: Password <br><br>
**3.Expected Result** <br><br>
Successful login and proceed to main email screen	<br><br>
**4.Actual Result** <br><br>
Successful login and proceed to main email screen	<br><br>
**5.Pass/Fail** <br><br>
Pass     <br><br>

# Test Case 2: Check results from entering Invalid User ID & Password
**1.Test Steps** <br><br>
Input a username/password combination that has not been created <br><br>
**2.Test Data** <br><br>
Username: Test12
Password: Passwoed <br><br>
**3.Expected Result**<br><br>
Message alerts user that user name and password combination was invalid	<br><br>
**4.Actual Result** <br><br>
Message alerted user that user name and password combination was invalid <br><br>
**5.Pass/Fail**<br><br>
Pass       <br><br>

# Test Case 3: Check for successfully sent message
**1.Test Steps** <br><br>
Inputting user, subject and body and selecting send <br><br>
**2.Test Data** <br><br>
Input: sender, receiver, subject, body  <br><br>
**3.Expected Result**<br><br>
Messages sent successfully to another user	<br><br>
**4.Actual Result** <br><br>
Messages sent successfully to another user	<br><br>
**5.Pass/Fail**<br><br>
Pass       <br><br>

# Test Case 4: Check for successfully received message
**1.Test Steps** <br><br>
Open user2's inbox <br><br>
**2.Test Data** <br><br>
N/A  <br><br>
**3.Expected Result**<br><br>
Message sent from user1 should appear in user2's inbox	<br><br>
**4.Actual Result** <br><br>
Message sent from user1 appeared in user2's inbox	<br><br>
**5.Pass/Fail**<br><br>
 Pass    <br><br>

# Test Case 5: Check for successfully sent attachment
**1.Test Steps** <br><br>
 User1 attaches attachment to email document<br><br>
**2.Test Data** <br><br>
Input: Attachment   <br><br>
**3.Expected Result**<br><br>
User1 successfully sends email with attachment to user2	<br><br>
**4.Actual Result** <br><br>
User1 successfully sends email with attachment to user2<br><br>
**5.Pass/Fail**<br><br>
Pass       <br><br>

# Test Case 6: Check for successfully received attachment
**1.Test Steps** <br><br>
 User 2 opens email in inbox with attachment <br><br>
**2.Test Data** <br><br>
Input: Attachment  <br><br>
**3.Expected Result**<br><br>
User2 successfully receives and opens email with attachment from user1		<br><br>
**4.Actual Result** <br><br>
User2 received and opened email with attachment from user1		<br><br>
**5.Pass/Fail**<br><br>
Pass       <br><br>

# Test Case 7: Check if user successfully searched for email with valid input
**1.Test Steps** <br><br>
User inputs another user's username into email search box <br><br>
**2.Test Data** <br><br>
 Input: username <br><br>
**3.Expected Result**<br><br>
User is able to successfully search through emails and find certain emails from certain usernames 	<br><br>
**4.Actual Result** <br><br>
User is able to successfully search through emails and find certain emails from certain usernames 	<br><br>
**5.Pass/Fail**<br><br>
 Pass      <br><br>

# Test Case 8: Check if user unsuccessfully searches for email with invalid input
**1.Test Steps** <br><br>
User inputs invalid username into email search box <br><br>
**2.Test Data** <br><br>
 Input: username <br><br>
**3.Expected Result**<br><br>
User is given error message if no emails match username search	<br><br>
**4.Actual Result** <br><br>
User is given error message if no emails match username search	<br><br>
**5.Pass/Fail**<br><br>
Pass       <br><br>

# Test Case 9: Check for successfully implemented forward function
**1.Test Steps** <br><br>
Forward function is triggered when user selects forward button during email dialog interaction <br><br>
**2.Test Data** <br><br>
Output: Forward function  <br><br>
**3.Expected Result**<br><br>
Formatted forward email should appear in draft section text box	<br><br>
**4.Actual Result** <br><br>
Formatted forward email appears in draft section text box	<br><br>
**5.Pass/Fail**<br><br>
  Pass     <br><br>

# Test Case 10: Check if user is able to successfully save and delete drafts
**1.Test Steps** <br><br>
 User can create save and delete draft<br><br>
**2.Test Data** <br><br>
Input: Text in Draft text box
<br><br>
**3.Expected Result**<br><br>
User can save draft to be sent at a later date	<br><br>
**4.Actual Result** <br><br>
User can save draft to be sent at a later date	<br><br>
**5.Pass/Fail**<br><br>
  Pass     <br><br>