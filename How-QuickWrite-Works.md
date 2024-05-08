# Sign In Screen
This screen begins by initializing 3 app variables that have a multitude of functions within the different app screens. App variables **reset** after each user session. It also initializes 2 stored variables accessed through the use of Google Firebase Authentication.

1. app variable date 
> This is used to store the current of the user when they sign up.

2. stored variable password
> This is used to store the users previously inputted password , making recurring sign ins quick and easy.

3. stored variable email
> This is used to store the users previously inputted email address, making recurring sign ins quick and easy.

4. app variable sessionEmail
> This is used to store the user's inputted email address.

5. app variable userID
> This is used to store the user's inputted password.

## Block Logic

* If a previously used email and password is detected using Firebase Authentication (they are not null), then set the email and password boxes to both the username and password.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_1.PNG)

* To set the correct date, making sure it is uniform for all users regardless of location, a time zone web API is used (you can find more information on this here: [Time Zone API](https://github.com/WParkerHolland/CSC305/wiki/Time-Zone-API-Used)). The date based on NY time zone is called and the substring for the date in year-month-day is set to the current date.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_2.PNG)

* If the user signing in does not have a username, navigate them to the username screen where they will pick one. This will be stored in the Firebase RTDB within the user's ID. The date is also stored within the RTDB as the user's last login.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_3.PNG)

* If the user is signing in for the first time that day, navigate them directly to the Prompt Screen where they will answer the new daily prompt. If they have logged in, navigate them to the home page. The date is also stored within the RTDB as the user's last login.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_4.PNG)

# Sign Up Screen

This screen, similar to the sign in screen, uses Google Firebase Authentication. 
* If the two passwords the user gives are not the same, an error message is given and the user has to resubmit the chosen password.
* Using Firebase Authentication, if the email given is valid and the passwords match/are valid, they will be prompted to validate their email.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_5.PNG)

# Username Screen

The user is only prompted to the username screen if they are new users and do not have a username yet, they will create one here. This screen uses Google Firebase Real Time Database (RTDB).

* The logic first checks if the users inputted username is valid (must be 4-16 characters long).
* If so, the username is stored in two separate areas in the Google Firebase RTDB connected to the user's unique user id.
* The user is then navigated to the Prompt Screen.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_6.PNG)

# Home Screen
