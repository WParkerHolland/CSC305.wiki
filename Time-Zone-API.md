# Web API Used to Coordinate New Prompts

### Our Problem...
One of the first issues we encountered when brainstorming our app logic was when we should release new prompts. Our development team wanted to make sure that new prompts were released at the same time for everyone, **regardless** of the location they were accessing the QuickWrite app from. 

### Our Solution!
In order to coordinate the daily release of new prompts we utilized this handy dandy time zone web API! This API allowed us to generate the date at any given time from a specified time zone.

Here is the URL for the API used: https://api.timezonedb.com/v2.1/get-time-zone

The Query Parameters used:
* **key**:PLP3VKF9OC2X
* **format**:json
* **by**:zone
* **zone**:America/New_York

This allowed for the universal release of new prompts in accordance with New York's time zone!