## Expert Guide

### url

Forum URL. Format must be:

http://s15.zetaboards.com/iCheckMovies/

**Note**: The URL must have a / character at the end!

### username

Forum username

### password

Forum password

### debug

This setting has two possible values: on / off

If the value is **on** the script won't update the forum, it won't save any configuration data, and it will output the rendered template to command line. This may be useful if you first want to see if the script works.

### longdelay / shortdelay

Threads are scanned in a queue one after another. Shortdelay is the number of seconds between each request. Longdelay is the number of seconds before starting the queue again.

Let's say we're monitoring three threads: A, B, and C:  
Process A  
Wait shortdelay  
Process B  
Wait shortdelay  
Process C  
Wait longdelay, until we start with A again

## Threads

A thread is defined with square brackets, e.g. [threadJapaneseChallenge]. The name must begin with lowercase _thread_. Threads can be added on-the-fly.

key=value pairs are as follows:

### threadid

The thread id

### forumid

The forum id

**Note:** Since v2.0b6 this is no longer needed

### endtime

Localtime for when the challenge ends. When the datetime is reached the program will remove the thread from being monitored and it will render a template file and make a new post to the thread with the winners (see templates below).

The endtime **must** be in the following format:

YEAR/MONTH/DAY HOURS:MINUTES:SECONDS

Any value that is less than 10 must have a zero before it, e.g.:

2020/01/01 06:06:06

The hours are in the range of 24 hours where midnight is 00 and day is 12.

This value can be changed on-the-fly.

### ignore

Comma-separated list of post ids to ignore.

This value can be changed on-the-fly.

## Templates

Each thread must have two template files: for first post and challenge finished post, e.g. threadJapaneseChallenge.html and threadJapaneseChallenge-winners.html.

Variables can be accessed with the syntax {{ variablename }}

Accessible variables:

forum_url: Forum URL  
thread.id: Thread id  
thread.forum_id: Forum id  
thread.section: Config script section name  
thread.end_time: Time the challenge is over  
thread.ignore: List of posts to ignore  
thread.last_page: Last processed page number  
thread.last_post_id: Last processes post id  
thread.title: Title of the thread  
thread.first_post_id: First post id  
thread.users: List of user objects with at least one seen film

thread.ignore and thread.users are lists. 

thread.ignore is a list of strings:

> {% for post_id in thread.ignore %}  
> {{ post_id }}  
> {% endfor %}

thread.users is a list of objects:

> {% for user in thread.users %}  
> Username: {{ user.username }}  
> Profile URL: {{ user.profile }}  
> Seen films: {{ user.seen }}  
> Last post with seen film data: {{ user.last_post }}  
> {% endfor %}

## Running the program

Running main.exe will run the program. To rescan a thread (recommended before posting the winners) call it with "main.exe -r" or "main.exe --reset".

## How scanning works

First it searches for all matches of "!seen N" where N is an integer. The last is selected. If N is 0 then that user is removed from results. If it's > 0 then that's number they've seen.

If it's not found then the last line with the largest number matching the following syntax is selected:

First: NUMBER PERIOD SPACE TEXT 
Regex: ^([0-9]+)\\.\\s+ 
Example: 10. Seven Samurai (1954)  
TEXT is ignored. If a line matches this pattern, it will set NUMBER as the "number of seen films" value for this user. If it finds a larger number in one of the lines below that line, it will use that NUMBER instead.

Another pattern is: NUMBER PERIOD? DASH NUMBER2 PERIOD SPACE TEXT  
Regex: ^[0-9]+\\.?\\-([0-9]+)\\.\\s+
Example: 8-10. Shorts  
Example: 8.-10. Shorts  
TEXT is again ignored. In this pattern NUMBER2 is used as the "number of seen films" value.