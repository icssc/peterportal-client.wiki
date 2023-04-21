# week

This is a file with the helper functions for getting the week for the currentWeek endpoint.

This helper makes use of the Day.js library. Day.js is necessary since the system time of the production server is NOT in PST/PDT. 
The way we calculate week number involves scraping and caching the instruction beginning/end dates for each quarter, then parsing the scraped date strings into Date objects. This step requires using Day.js since, by default, the JavaScript Date class will create Dates in reference to the system time zone. 
We want dates to be creating in reference to PST/PDT.