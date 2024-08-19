**TC_1**

**Title:** Login with valid credentials.

**Description:** User will validate that is able to login into the application using a valid set of credentials.

**Preconditions:** Login page will be open. User is already register into the application.

**Steps:** 
1. Fill in a valid email into the email field.
1. Fill in a valid password into the password field.
1. Press the "Login" button.

**Expected result:** User is able to login into the application.



**TC_2**

**Title:** User will not login by filling the password field only

**Description:** User will validate that is not able to login into the application by filling the password field only.

**Preconditions:** Login page will be open.User is already register into the application.

**Steps:**
1. Leave the email field empty.
1. Fill in a valid password into the password field.
1. Press the "Login" button.

**Expected result:** User is not able to login into the app and a validation msg will appear informing the user that there are missing credentials.


**TC_3**

**Title:** Using a valid email and invalid password user will not login.

**Description:** User will validate that is not able to login into the application by filling the password field only.

**Preconditions:** Login page will be open. User is already register into the application.

**Steps:** 
1. Fill in a valid email into the email field.
1. Fill in an invalid password into the password field.
1. Press the "Login" button.

**Expected result:** User is not able to login into the app and a validation msg will appear informing the user that the password is invalid.


