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

* To set the correct date, making sure it is uniform for all users regardless of location, a time zone web API is used (you can find more information on this here: [Time Zone API](https://github.com/WParkerHolland/CSC305/wiki/Time-Zone-API)). The date based on NY time zone is called and the substring for the date in year-month-day is set to the current date.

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

### User Search Feature

* The app variable otherUserID is initialized to " ", this will be used in the username search logic.
* When the search button is pressed, see if a user ID contains the username that is inputted in the search bar (if not null) within the RTDB.
* If the username exists in the database, set otherUserID to the matching usernames user ID. This will be used later on in the other profile screen, allowing for the searched user's information to be displayed to the current user.
* Then navigate the user to the Other Profile Screen.
* If the username does not exist, show the designated error message.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_7.PNG)

### Hamburger List 

In this screen and others navigated to after the sign in process, the user can click the hamburger list in the top left hand corner of the UI. This will give the user multiple **navigation** options. On this specific page, the user will be prompted with the options to:

1. Sign Out 
> This will navigate you to the Sign Out Screen where you are able to sign out of your account.
2. Rate App
> This will navigate you to the Rating Screen where you are able to rate the app out of 10 (used to collect NPS metric within the app).
3. Profile
> This will navigate you to the Profile Screen where you are able to see your profile.

This is used throughout the app with the same logic and functionality, however some of app screens have different navigation options.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_8.PNG)

### Practice Prompts & View Others Buttons

These two buttons navigate the user to separate app pages, one for viewing and responding to practice prompts (PracticePrompts) and another to view other user's responses to the daily prompt (Other Prompts Screen).

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_9.PNG)
![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_10.PNG)

### Display User's Daily Response

The main function of the Home Screen is to show the user's their prompt response for the day and to give the user choices for navigation. If the user does not select 'anonymous' mode during prompt submission, the user's response is pulled from the RTDB and displayed on the screen.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_11.PNG)

If the User selects the 'anonymous' mode during prompt submission, the user's prompt is stored under the property 'anonymous' within the RTDB and this is displayed on the screen.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_12.PNG)

To display the like counter for the response, if there is no current likes assign it 1. If it has likes from other users, display this integer. This is stored within the RTDB under the 'likes' property of each response.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_13.PNG)

# Profile Screen

### Display User information
This screen's main purpose is to display the user's personal information such as their picture, username, and email address associated with the account.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_14.PNG)

### Take New Photo
Using Thunkable's built in 'photo from camera' function, we are able to upload a photo taken directly from the user's device and store this as the property of 'picture' under their user ID within the RTDB.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_15.PNG)

### Choose Photo From Library
Using Thunkable's built in 'photo from photo library' function, similarly to the Take New Photo logic, we are able to upload a photo directly from the user's photo library and store this as the property of 'picture' under their user ID within the RTDB.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_16.PNG)

### Change Username
This gives the user the option to change their initially chosen username from sign up. If the new username entered is valid (between 4 and 16 characters) then 3 things will happen:
1. The user's username is set to 'null' within the 'userNames' object in the RTDB, this is how users are searched for and is a complete set of all user ID's and corresponding usernames.
2. The user's username is set to the text inputted by the user
3. The username is set to the corresponding user ID within the 'userNames' object in the RTDB.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_17.PNG)

# Other Profile Screen
This screen is similar to that of the Profile Screen, in the sense that it displays the searched user's picture, username, and most recent shared prompt. Using the app variable 'otherUserID' obtained from the Home Screen search logic, the user's information is retrieved from the RTDB using their ID.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_18.PNG)
