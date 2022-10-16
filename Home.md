# Introduction
##### UoS-Timetable-Downloader is an easy-to-use project, you just need to inputs, the timetable URL from https://firstyearmatters.info and the targetted trimester week 1 start date.

# Example 
```
// replace with your own timetable and trimester start date
$calendars = getCalendars('https://firstyearmatters.info/timetables/2022.1-CC1.5.html', '19/9/2022');

print_r($calendars);
```

# Output
```
Array
(
    [custom] => http://localhost/timetables/2022.2-CC1.5.ics
    [google] => https://calendar.google.com/calendar/u/0/r?cid=http://localhost/timetables/2022.2-CC1.5.ics&pli=1
    [yahoo] => https://calendar.yahoo.com/subscribe?ics=http://localhost/timetables/2022.2-CC1.5.ics&name=2022.2-CC1.5
    [default] => webcal://http://localhost/timetables/2022.2-CC1.5.ics
)
```