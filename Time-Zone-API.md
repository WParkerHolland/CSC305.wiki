# Web API Used to Coordinate New Prompts

## Introduction
In the dynamic world of app development, synchronizing content delivery across different geographic locations can pose a significant challenge. For QuickWrite, a creative writing app that thrives on daily user engagement, the timely and consistent release of new writing prompts is crucial. Our development team was tasked with ensuring that all users, regardless of their location, receive these prompts simultaneously.

## The Challenge
The primary challenge we faced was managing the release of new prompts across multiple time zones. Our goal was to maintain uniformity in the availability of new content, ensuring that every user experiences the same level of freshness and opportunity for creativity at the start of their day. This was particularly important as QuickWrite has a global user base, and discrepancies in prompt release could lead to inconsistencies in user experience and engagement.

## Our Solution: Time Zone Web API
To address this challenge, we integrated a reliable Time Zone Web API into our system. This API plays a pivotal role in synchronizing the release times of new prompts by aligning them with a standard time zone. We chose New York's time zone as our standard to maintain consistency.

### API Integration Details
Here’s how we integrated the Time Zone Web API into QuickWrite:

- **API Endpoint**: `https://api.timezonedb.com/v2.1/get-time-zone`
- **Key Functionality**: The API provides accurate, real-time time zone information, which is crucial for our scheduling logic.
- **Query Parameters**:
  - `key`: PLP3VKF9OC2X (API access key)
  - `format`: json (ensures the output is in JSON format, which is easy to integrate and manipulate within our app logic)
  - `by`: zone (specifies that the query is looking for time zone data)
  - `zone`: America/New_York (sets the standard time zone to which all prompt releases are synchronized)

### Implementation in QuickWrite
The integration of this API allows our backend system to query the current time in New York and schedule the release of prompts accordingly. Each day, at a predetermined time in New York, the API is queried, and the response determines the release of new prompts across the platform
