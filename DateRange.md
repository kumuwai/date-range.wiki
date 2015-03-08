The DateRange class provides a convenient way to handle formatted date ranges. It lets you do things like this:

```php
$range = DateRange::make('2/1/2014');
$range->start_sql;     // returns 2014-02-01
$range->title          // returns "For Saturday, February 1, 2014" 
```

Using the DateRange class, you can initialize dates from many different formats, and output them to styles specified via the configuration file.

Several range styles are included by default:

    Style Name  | Example
    ------------|-----------------------------------------------------
    title       | From Friday, July 25, 2014 to Saturday, July 26, 2014
    url         | start=2014-07-25&end=2014-07-26
    default     | 7/25/2014 – 7/26/2014



Usage
--------

### Setting start and end dates

Enter a start and (optional) end date. DateRange uses Carbon internally to set dates, so you can use any method that Carbon uses to make a DateRange object. For instance, all of these strings are valid:

```php
$dates = new DateRange();                      // defaults to today
$dates = new DateRange('today');
$dates = new DateRange('today', 'tomorrow');
$dates = new DateRange('today', 'next Friday');
$dates = new DateRange('today', 'last day of this month');
$dates = new DateRange('today', 'first day of next month');
...etc.
```

You can also build a DateRange object from a DateTime object:

```php
$dates = new DateRange(new DateTime("2014-01-09 11:14:15.638276"));
```

or from a timestamp:

```php
$dates = new DateRange(1388679600);
```

If you do not specify an end date, the end will automatically be set to the start date.


### Outputting Dates and Date Ranges

You can output the start date, end date, or full range in a variety of styles. Specific styles are defined in the configuration file. Outputting data is done using the `value_style` notation, where `value` is start, end, or range, and `style` is the output style you want to use. So,

    start_short       output the start date in the short format (n/j/Y)
    end_short         output the end date in the short format
    range_short       output the range in a short format
    short             output the range in a short format

The predefined formats are described above.

Each format can also have a range delimiter. This will enter text before, in the middle, and after two dates. If the start and end date are the same, it will use an alternate notation. So, for instance, a title will show up in one of these two ways:

    For Friday, July 25, 2014                                       // for one date only
    From Friday, July 25, 2014 to Saturday, July 26, 2014           // for a range of dates

You can also combine the style with the range delimiters, eg:

    range_short_title:   From 7/25/2014 to 7/26/2014
    short_title:         (same)

You can also specify a closure in the configuration file to do more advanced calculations, such as the difference in days between two dates. For instance,

    'days' => function($start, $end) { 
        return $end->diffInDays($start); 
    },

Note that, if the dates are not valid objects (eg, one or both of the dates is not available), the configuration value `none.calculations` will be returned for any calculation.
