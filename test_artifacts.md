## Test Plan

**Objectives**: The primary objective of this test plan is to verify and validate the login functionality. We will check whether the system properly authenticates users by accepting correct credentials and rejecting incorrect ones. We will also ensure that successful login leads to the dashboard and incorrect attempts trigger an appropriate error message. 

**Scope**: This test plan covers the user login functionality of the system. 

**Responsibilities**: Software Testers will be responsible for executing the test cases and examining the results. Any bugs found will be reported to the development team for resolution. The tester will re-test the system after the bugs are resolved.

## User Scenarios

1. **Scenario 1: Successful Login**: The user enters a valid email and correct password, submits the form, and is directed to the dashboard.

2. **Scenario 2: Login with incorrect credentials**: The user enters a valid email but incorrect password, submits the form, and receives an error message indicating that the credentials are incorrect.

3. **Scenario 3: Login with non-existing credentials**: The user enters an email that is not associated with any account in the database along with any password, submits the form, and receives an error message indicating that the account does not exist.

4. **Scenario 4: Login with empty fields**: The user leaves either or both fields empty and tries to submit the form, receiving an error message indicating that fields cannot be left blank.

## Test Data

1. **Test Data for Scenario 1**: Email: `correctemail@test.com`, Password: `CorrectPassword123`
2. **Test Data for Scenario 2**: Email: `correctemail@test.com`, Password: `IncorrectPassword123`
3. **Test Data for Scenario 3**: Email: `noaccount@test.com`, Password: `RandomPassword123`
4. **Test Data for Scenario 4**: Email: ` `, Password: ` `