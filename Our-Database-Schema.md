# Our JSON Schema and Logic Explanation

## Database Schema Overview
Our Firebase Realtime Database is structured to support the dynamic needs of the QuickWrite app. This organization ensures data is accessible and organized for features such as user management, prompt handling, and analytics.

```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "metrics": {
      "type": "object",
      "properties": {
        "date": {
          "type": "object",
          "properties": {
            "dailyAdopted": { "type": "integer" },
            "promptsWritten": { "type": "integer" }
          },
          "required": ["dailyAdopted", "promptsWritten"]
        },
        "userTotal": { "type": "integer" }
      },
      "required": ["date", "userTotal"]
    },
    "practicePrompts": {
      "type": "array",
      "items": { "type": "string" }
    },
    "prompts": {
      "type": "object",
      "properties": {
        "date": {
          "type": "object",
          "properties": {
            "prompt": { "type": "string" },
            "responses": {
              "type": "array",
              "items": { "type": "string" }
            }
          },
          "required": ["prompt", "responses"]
        }
      },
      "required": ["date"]
    },
    "rating": {
      "type": "object",
      "patternProperties": {
        "^[a-zA-Z0-9_-]+$": {
          "type": "object",
          "properties": {
            "reason": { "type": "string" },
            "stars": { "type": "integer" }
          },
          "required": ["reason", "stars"]
        }
      }
    },
    "userNames": {
      "type": "object",
      "patternProperties": {
        "^[a-zA-Z0-9_-]+$": {
          "type": "object",
          "properties": {
            "userID": { "type": "string" }
          },
          "required": ["userID"]
        }
      }
    },
    "users": {
      "type": "object",
      "patternProperties": {
        "^[a-zA-Z0-9_-]+$": {
          "type": "object",
          "properties": {
            "lastLogin": { "type": "string" },
            "username": { "type": "string" },
            "responses": {
              "type": "array",
              "items": { "type": "string" }
            }
          },
          "required": ["lastLogin", "username", "responses"]
        }
      }
    }
  },
  "required": ["metrics", "practicePrompts", "prompts", "rating", "userNames", "users"]
}
```

## Application Logic and Data Flow
### Sign In and User Session
Upon launching QuickWrite, users are greeted by the Sign In Screen where critical variables are initialized:

- **App Variables**: Manage session-specific data like `sessionEmail` and `userID`.
- **Stored Variables**: Utilize Firebase Authentication to remember `password` and `email` for quicker subsequent logins.

### User Actions and Responses
Depending on whether the email and password are previously stored (i.e., not null), the app automatically populates these fields, enhancing user convenience.

- **Date Handling**: A Time Zone API ensures that all users, regardless of their location, see the current date in NY time zone format.
- **New User Flow**: New users without a username are directed to choose one, which is then stored in Firebase RTDB linked to their unique user ID.

### Prompt Interaction
After signing in, the app checks if the user has already interacted with the day's prompt:
- **First-time users** of the day go directly to the Prompt Screen to engage with the new daily prompt.
- **Returning users** are navigated to the Home Screen, showing their last interaction or response.

### Additional Features
- **Username Creation and Validation**: During sign-up or when setting a new username, the app ensures the username is within the 4-16 characters range and stores it in Firebase RTDB.
- **User Search**: On the Home Screen, users can search for others by username. If found, it navigates to that user's profile screen.
- **Rate and Feedback**: Users can rate the app and provide feedback, which are stored under the user's ID in RTDB.

### Navigation and User Interaction
- **Hamburger Menu**: Provides navigation options like Sign Out, Rate App, and View Profile, consistent across various screens.
- **Practice Prompts**: Administered through a dedicated screen that pulls random practice prompts from RTDB, offering users creative writing exercises.

### Profile Management
- **Photo Updates**: Users can update their profile picture using the camera or photo library, with the new photo stored in RTDB under their user ID.
- **Username Updates**: Users can change their username via a dedicated screen; changes are reflected in the RTDB immediately.