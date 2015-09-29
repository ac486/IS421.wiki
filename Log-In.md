This screen will be for existing users to log in so that they can access the website
<h1>User Story</h1>
As an Account Owner, I can log in with my username/email and password so that I can access my account. 

<h2>Scenarios</h2>
Scenario 1: Wrong password
Given that the user has an account,
And he/she forgets his/her password,
When he/she attempts to log in with the incorrect password,
Then the website will deny the user access
And be redirected to log in again
<br><br>
Scenario 4: Successful Signon
Given that the user inputs the correct username and password
When the user clicks on “sign in”
The website will bring the user to the dashboard to his/her account