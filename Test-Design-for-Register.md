# Description
User will register with valid credentials. Also the user will check that using an invalid set of credentials all validation messages will appear and will not be able to register. 

# Preconditions
The registration page is open. 

# Steps
1. [UI] All fields and checkboxes are visible on the registration page
1. [UI] Registration button is visible on the registration page
1. All fields are editable on the registration page
1. Verify that the "Inregistrare" button can be clicked
1. User is not able to register by letting all the fields empty
1. User will  register with @yahoo.com email  and a valid password that contains at least 10 characters, one big letter, small letter , a special character and a numeric one
1. User will register with @gmail.ro and a valid password and a valid password that contains at least 10  characters, one big letter, one small letter, a special character and a numeric one
1. User is not able to register using a valid email and a password has only a numeric character and at least 10 letters
1. User is not able to register using an invalid email
1. User is not able to register using an invalid password
1. User is not able to register with an email that is already registered
1. User is not able to register using a password that has a special and a numeric character and less then 10 letters
1. User is not able to register using a password that has only a numeric and a special character
1. User is not able to register using a differed confirmation password from the one use in the password field
1. User is not able to register with an invalid email and a valid password.
1. User is not able to register using a valid email, an invalid password and an invalid password confirmation
1. User is not able to register using a invalid email, valid password and an invalid password confirmation
1. User is not able to register using a valid email, valid password and an invalid password confirmation
1. User is not able to register by letting the username field empty and fill in all the other fields with invalid credentials
1. User is not able to register by letting the email field empty and fill in all the other fields with valid credentials except the confirmation password.

# Expected result

1. The registration button is visible on the page
1. All fields are editable
1. The "inregistrare" button can be clicked and has the right format
1. A validation msg is triggered "please fill in this field"
1. User is able to register into the app
1. User is able to register into the app
1. User is not able to register into the app
1. User is unable to register into the app and a validation msg is triggered for an invalid email
1. A validation msg is triggerd for an invalid password "…."
1. A validation msg is triggerd for an email that is already in use "…."
1. User is not able to register into the app
1. User is not able to register into the app
1. User is not able to register into the app
1. User is not able to register into the app
1. User is not able to register into the application and a validation msg is triggered
1. User is not able to register into the application and a validation msg is triggered
1. user is not able to register into the application and a validation msg is triggered
1. User is not able to register into the application and the validation msg for empty field is displayed for username. Also the validation msg for wrong email and password format is triggered.
1. User is not able to register into the application and the validation msg for empty field is displayed for email.


<img width="519" alt="Screenshot 2024-08-16 at 16 56 30" src="https://github.com/user-attachments/assets/19b5a86c-d429-4da9-92e8-fca41bef3999">

<img width="520" alt="Screenshot 2024-08-16 at 16 56 44" src="https://github.com/user-attachments/assets/7033105f-b1ac-419e-a501-071b35ca3fa7">

