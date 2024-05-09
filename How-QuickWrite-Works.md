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

# Prompt Screen

### Prompt Timer
This screen initializes the app variables:

* MINUTES
> This is initialized at 14 and is to keep track of each minute the user has left in the countdown. 
* SECONDS
> This is initialized at 59 and is to keep track of each second the user has left within each minute. 
* CanWrite
> This is initialized as 'true' and keeps track of then the user is out of time on the countdown and the prompt is automatically submitted.

While the variable 'CanWrite' is true, 'MINUTE' is decremented by 1 each time 'SECONDS' reaches < 0. 'SECONDS' is decremented by 1 every second using the built in wait logic in Thunkable. When 'SECONDS' reaches < 0 'MINUTE' is decremented as well as 'SECONDS' is reset to 59. When 'CanWrite' is false, the prompt is automatically submitted using the 'submitPrompt' function.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_19.PNG)

### Prompt Submission
Each time a new prompt is submitted, it must be added to the RTDB. 
* A new JSON object is created of the response containing the user ID of the author, the response text itself, if it is anonymous, and initializing the responses likes at 1.
* This object is stored in the RTDB within the prompts/ cloud variable under the date when the response was submitted.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_20.PNG)

* The same thing is done to store the response within the users/ cloud variable and is stored under the user's ID rather than the current date.
* The user is then navigated to the Home Screen.

# Other Prompts Screen
This screen allows you to see other user's responses to the daily prompt and allows you to visit their profile if you choose to do so. 

### Update Prompt Function
This function initializes multiple new app variables that will be explained throughout this explanation. The function contains three major statements:
1. If the length of 'responsesArray' > 'totalPrompts' - 1,
> * 'responsesArray' is an array of all the number of responses for that day's prompt, used to keep track of which response has been viewed already
> * 'totalPrompts' is the number of total responses submitted for that day. Each time this screen opens, the promptsWritten property is obtained from the RTDB and stored as this app variable.

> This means that we have traversed through all the responses or there were none to begin with and the prompt label's text is displayed as "You have seen all public prompts submitted today." 

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_23.PNG)

2. Else if the user submitted the response matching the 'promptsCounter' number **or** there is an anonymous response matching the 'promptsCounter' number **or** the 'responsesArray' contains 'promptsCounter' number,
> * 'promptsCounter' is an integer to keep track of each response in the 'responsesArray' that has been viewed by the user

> If either of these are true, make sure that 'responsesArray' contains 'promptsCounter' number and if it does not add it to it.

> Then randomly choose another 'promptsCounter' from 0 and 'totalPrompts' - 1 and then call the updatePromptLabel again.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_24.PNG)

3. Else (if the response has not been viewed yet),
> Set the author's information to the UI via the use of the 'promptsCounter'.

> * 'thePrompt' is an app variable that is used to store the currently displayed prompt.

> Set 'thePrompt' to the property of the users prompt for that given date.

> Lastly, add the 'promptsCounter' number to the 'responsesArray' and display 'thePrompt' as the current prompt label.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_25.PNG)

### Visiting Author's Profile
This screen initializes the app variable 'otherPromptUserID' which is used to keep track of each prompt's author. For each prompt that is viewed, the user ID of that author will be set to the 'otherPromptUserID' variable and from here, if the user would like to visit the author's profile, the app variable 'otherUserID' will be set to this before navigation. If you would like to visit a user's profile you can simply click on either their profile picture or their username, and you will be directed to their corresponding Other Profile Screen.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_21.PNG)
![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_22.PNG)

# Practice Prompts Screen
This screen displays a randomized practice prompt that is selected from the RTDB and displays it to the user.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_26.PNG)

# Sign Out Screen
This screen gives the users 3 different options, they can either sign out, stay signed in, or reset their password.

If the user signs out they are logged out using Firebase and navigated back to the Sign In Screen.

If the user stays signed in, they are navigated directly back to the Home Screen.

If the user chooses to reset their password, they are directed on how to reset their password via their email through Firebase.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_27.PNG)

# Rating Screen
When the rating screen opens the user is prompted to rate the app 1-10 using star icons. This rating is saved as a cloud variable called /stars within the rating object and is saved in the RTDB by the user's user ID. After the rating the user can give additional feedback and this is then saved as the cloud variable /reason within that user's rating.

The user is then navigated directly to the Home Screen.

![](https://github.com/WParkerHolland/CSC305/blob/main/logos/wiki_images/csc305_28.PNG)