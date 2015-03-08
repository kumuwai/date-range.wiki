This shows the built-in formatting results for the date range

```php
$dates = new DateRange('1/1/15','2/1/15');
```

You can specify any formats that you want.

Style Name  | Example Result
------------|---------------------------------------------------------------
default     | 1/1/2015 – 2/11/2015
title       | From Thursday, January 1, 2015 to Wednesday, February 11, 2015
url         | start=2015-01-01T000000-1000&end=2015-02-11T000000-1000
long        | Thu, Jan 1, 2015 12:00am – Wed, Feb 11, 2015 12:00am
full        | 1/1/2015 12:00am – 2/11/2015 12:00am
time        | 12:00am – 12:00am
short       | 1/1/2015 – 2/11/2015
tiny        | 1/1/15 – 2/11/15
pad         | 01/01/15 – 02/11/15
padded      | 01/01/2015 – 02/11/2015
month_name  | January – February
month_year  | January 2015 – February 2015
day_detail  | Thursday (1/1/2015) – Wednesday (2/11/2015)
day_only    | 1/1 – 2/11
sql         | 2015-01-01 – 2015-02-11
sql_date    | 2015-01-01 00:00:00 – 2015-02-11 00:00:00
datetime    | 2015-01-01 00:00:00 – 2015-02-11 00:00:00
timestamp   | 1420106400 – 1423648800
days           | 41
months         | 1
decimal        | 0
sql_range      | Array
human          | 1/1/2015 at 12:00am
Date           | 2015-01-01 – 2015-02-11 
FormattedDate  | Jan 1, 2015 – Feb 11, 2015 
Time           | 00:00:00 – 00:00:00 
DateTime       | 2015-01-01 00:00:00 – 2015-02-11 00:00:00 
DayDateTime    | Thu, Jan 1, 2015 12:00 AM – Wed, Feb 11, 2015 12:00 AM 
Atom           | 2015-01-01T00:00:00-10:00 – 2015-02-11T00:00:00-10:00 
Cookie         | Thursday, 01-Jan-2015 00:00:00 HST – Wednesday, 11-Feb-2015 00:00:00 HST 
Iso8601        | 2015-01-01T00:00:00-1000 – 2015-02-11T00:00:00-1000 
Rfc822         | Thu, 01 Jan 15 00:00:00 -1000 – Wed, 11 Feb 15 00:00:00 -1000 
Rfc850         | Thursday, 01-Jan-15 00:00:00 HST – Wednesday, 11-Feb-15 00:00:00 HST 
Rfc1036        | Thu, 01 Jan 15 00:00:00 -1000 – Wed, 11 Feb 15 00:00:00 -1000 
Rfc1123        | Thu, 01 Jan 2015 00:00:00 -1000 – Wed, 11 Feb 2015 00:00:00 -1000 
Rfc2822        | Thu, 01 Jan 2015 00:00:00 -1000 – Wed, 11 Feb 2015 00:00:00 -1000 
Rfc3339        | 2015-01-01T00:00:00-10:00 – 2015-02-11T00:00:00-10:00 
Rss            | Thu, 01 Jan 2015 00:00:00 -1000 – Wed, 11 Feb 2015 00:00:00 -1000 
W3c            | 2015-01-01T00:00:00-10:00 – 2015-02-11T00:00:00-10:00
