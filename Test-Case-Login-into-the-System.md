### Preconditions
* User is registered
* User clicked the login button came to login page

Assume that the user's username is 'musiclover99', e-mail address is 'musiclover99@gmail.com' and password is 'Qwer1234'

Test Case Scenario|Test Steps|Expected Results|Actual Results|Pass/Fail
------------------|----------|----------------|--------------|---------
User with valid login info|1. User types 'musiclover99' in username field or 'musiclover99@gmail.com' in e-mail address field.<br> 2. User types 'Qwer1234' in password field. <br>3. User clicks Login button or presses Enter key.|User logs in successfully and is redirected to the home page| | |
User with invalid password|1. User types 'musiclover99' in username field or 'musiclover99@gmail.com' in e-mail address field.<br> 2. User types 'Qwer123**7**' in password field. <br>3. User clicks Login button or presses Enter key.|An error message displayed stating "Wrong username or password"| | |
User with invalid username or e-mail address|1. User types 'music**k**over99' in username field or 'musickover99@gmail.com' in e-mail address field.<br> 2. User types 'Qwer1234' in password field. <br>3. User clicks Login button or presses Enter key.|An error message displayed stating "Wrong username or password"| | |
User with valid social media account|1. User clicks Login with Facebook or Login with Google button.<br> 2. User logs into the social media account. |User logs in successfully and is redirected to the home page| | |
User with invalid social media account|1. User clicks Login with Facebook or Login with Google button.<br> 2. User cannot log into the social media account. |An error message displayed stating "Could not log in"| | |
