# week

This is a file with the helper functions for getting the week for the currentWeek endpoint.

This helper makes use of the Day.js library. Day.js is necessary since the system time of the production server is NOT in PST/PDT. 
The way we calculate week number involves scraping and caching the instruction beginning/end dates for each quarter, then parsing the scraped date strings into Date objects. This step requires using Day.js since, by default, the JavaScript Date class will create Dates in reference to the system time zone. 
We want dates to be creating in reference to PST/PDT.

The week is calculating by getting calculating the difference in number of weeks (rounded down to an integer) between the start of the quarter and the current date and time.

Quarter mappings, which contain the instruction start and end dates for each quarter in the current year, are scraped from the registrar (i.e. [2022-2023](https://www.reg.uci.edu/calendars/quarterly/2022-2023/quarterly22-23.html)), parsed into a date using Day.js, and then cached in Mongo.

The current quarter is determined using the currentQuarter helper.