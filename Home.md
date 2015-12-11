Welcome to the challenger wiki!

On this page I will guide you through the script setup step-by-step. Note that the Wiki is only correct for the latest release.

1) Go to the releases page and download the latest Windows executable: https://github.com/labyrinthofdreams/challenger/releases  
2) Install the program  
3) Go to the program installation directory (C:\Program Files (x86)\Challenger)  
4) Open config.ini in a text editor  
5) Fill the missing values. Let's see what they mean:  

If you want a shorter guide see the [Expert Guide](https://github.com/labyrinthofdreams/challenger/wiki/Expert-Guide).

Or see the [Just Scan The Bloody Thread!](https://github.com/labyrinthofdreams/challenger/wiki/Just-Scan-The-Bloody-Thread!) page.

### url

This is a URL to the forum. It must be in the following format:

http://s15.zetaboards.com/iCheckMovies/

If you're using this on another forum replace iCheckMovies with your forum name

**Note**: The URL must have a / character at the end!

### username

This is your username!

### password

This is your password!

### debug

This setting has two possible values: on / off

If the value is **on** the script won't update the forum, it won't save any configuration data, and it will output the rendered template to command line. This may be useful if you first want to see if the script works.

### longdelay / shortdelay

The program scans a _list_ of threads. When a thread has been scanned, the script needs to (or should) wait a little before making another request because the forum has a time limit to prevent posting too often. The short delay is the number of seconds between each request. If the last post in the list has been reached, long delay will be used as delay. If the script doesn't find any new posts in a thread and if the list has not been processed all the way, the script will skip the short delay value and go straight to the next thread.

Let's say we're monitoring three threads: A, B, and C:  
Process A  
Wait shortdelay  
Process B  
Wait shortdelay  
Process C  
Wait longdelay, until we start with A again

The default values are reasonable and there's really no need to change them. You can change the value of long delay if you wish.

Now we get to the important part. When you see square brackets [] with text between them, it's called a "section". The default configuration file has three sections: forum, script, thread0. If the text begins with the lowercase word "thread", the section refers to a monitored thread on the forum and all the key=value pairs under it refer to that thread. If you want to add more threads, you must copy-paste the section with all the key=value pairs and give it a unique name. Threads can be added and removed on-the-fly. A monitored thread section can be named anything, the only thing that matters is it must begin with the lowercase word "thread". By default we have a template for "thread0". You can rename this to e.g. threadJapaneseChallenge to give it a more descriptive name. Now let's look at the variables under the section:

### threadid

This is the _thread id_. You can find this value in the URL when the thread has been opened. For instance in the URL below, the thread is **8024980**.

http://s15.zetaboards.com/example/topic/8024980/1/

### forumid

**Note:** Since v2.0b6 this is no longer needed

This is the _forum id_ where the thread was posted. To find this value open the forum section where the thread was posted. If the thread was posted under a section called "Challenges" on the iCM forum then the value is **3033868**

### endtime

This is the datetime when the challenge will finish. This is your local time. When the datetime is reached the program will remove the thread from being monitored and it will render a template file and make a new post to the thread with the winners (see templates below).

The endtime **must** be in the following format:

YEAR/MONTH/DAY HOURS:MINUTES:SECONDS

Any value that is less than 10 must have a zero before it, e.g.:

2020/01/01 06:06:06

The hours are in the range of 24 hours where midnight is 00 and day is 12.

This value can be changed on-the-fly. If you do not want to set a specific time for when the challenge ends keep the default value and when you're ready to post the results change the year to a past year.

### ignore

This is a comma separated list of post ids that will be ignored by the script. The first post is ignored by default. You can find the post id by clicking the link called "Post #N" where N is an integer value. This will take you to the single post view and the post id is the value after p= in the URL, e.g. the post id below is **8063665**.

http://s15.zetaboards.com/example/single/?p=8063665&t=8024980

Example list of ignored posts:

ignore=8063665,8063666,8063667
or
ignore=8063665, 8063666, 8063667

Spaces are removed by the program.

This value can be changed on-the-fly.

## Templates

Next go to the template directory in the Challenger installation directory. 

When the script finds new posts and updates the first post or when it posts the last post with the winners it needs to look up something called a _template file_. The template files contain the content of the posts.

There's two template files for each thread and we'll look at both.

First post template file:

When the script finds new updates it must update the first post. To do this, it will look for a file in the template directory called threadSectionName.html where SectionName is the name of the section. Remember earlier when we renamed our thread section to threadJapaneseChallenge? The program would therefore look for a file called threadJapaneseChallenge.html. It takes the contents of the file, renders it, and edits the post. Typical first post will contain at least the following:

> [center][big][big][big][big][b]Rewatch challenge[/b][/big][/big][/big][/big][/center]

> [b]Goal:[/b]

> Rewatch as many films as possible.

> [b]Rules:[/b]

> - Only rewatches
> - A feature film (Anything 40 minutes or over) counts as one entry
> - A total of 60 minutes of short films count as one entry
> - For Mini-Series (40 minute episodes or longer) each episode counts as an entry
> - For Mini-Series with shorter episodes, the 60 minute rule applies

> [b]Challenge runs from August 1st, 2015 to August 31st, 2015[/b]

> Participants:

We will look at how to add the participants in a minute, but first something simpler.

When the script renders a file, a _template engine_ takes the contents, looks for tags to replace with some value, and returns the contents with the tags replaced. For instance, if we were to write {{ name }} in the template file, it would attempt to replace _name_ with some value. The program does not expose anything called "name" to the template file so the substitution would fail. But if we were to write {{ thread.id }}, it would work, because the program exposes an object called "thread" that has a member called "id". It would replace the whole thing with the thread id. Valid names you can use in the template files are:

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

Two of the names are _lists_. To output them in the template file, you need something called a _loop_. To output the list of ignored posts, you would write the following piece of code in the template file:

> {% for post_id in thread.ignore %}  
> {{ post_id }}  
> {% endfor %}

Everything between the first and third line is repeated for each post_id.

You can add - after post_id to prevent the template engine from inserting two newlines: {{ post_id -}}

The list of users contains a list of _objects_ so outputting them is slightly different. Since they're objects, you must access available members in them. To output users you would write the following:

> {% for user in thread.users %}  
> Username: {{ user.username }}  
> Profile URL: {{ user.profile }}  
> Seen films: {{ user.seen }}  
> Last post with seen film data: {{ user.last_post }}  
> {% endfor %}

The code above shows you all the members that belong to each user object. You don't have to refer to all of them. You may want to just write a simple list so the following would do:

> {% for user in thread.users %}  
> {{ user.seen }} - {{ user.username }}  
> {% endfor %}

To output them neatly in a table, use the following:

> [table=2,Participants,1]Username[c]Seen  
> {% for user in thread.users %}  
> [c]{{ user.username }}[c]{{ user.seen }}  
> {% endfor %}  
> [/table]

Now that you know how to use template files, the other template the program will look for is the one for winners. When the **endtime** (see above) is reached, the program will remove that thread from being monitored and will make a new post with the winners. The template file it will search for in the template directory is threadSectionName-winners.html, e.g. threadJapaneseChallenge-winners.html.

## Running the program

Now the last thing to do is to run the program. You can either double-click the main.exe file or go to Start->All Programs->Accessories->Command Prompt, then type cd "C:\Program Files (x86)\Challenger", press enter, type main.exe, and enter again.

If you need to ignore or rescan a thread for whatever reason, then instead of just typing main.exe on the command prompt, you would write "main.exe -r" or "main.exe --reset". Both do the same thing. They force a rescan for all threads.

## How scanning works

One last piece of information you need to know and need to explain to users is how _scanning_ works. The program will search for all new posts in a thread and iterate through them one by one. When it scans a post, it goes through each line one by one. It will attempt to find if it contains any number of films seen patterns. The script ignores quotes.

First it will search for lines that match the following pattern: !seen N, where N is a number. It can appear anywhere in the post. The last found !seen N command in a post will be used. If it finds a !seen N command where N is greater than 0, that number will be set to the user's "number of seen films" value. A value of 0 will _remove_ that user from the results. They can post again to participate again. The !seen N command can be used for instance if a user quotes another user or posts a numbered list that would accidentally be counted as that user's "number of seen films" value. So if the user has seen 10 films they would add !seen 10 to their post.

If it does not find any !seen N commands, it will attempt to find the following two patterns (these patterns are only matched at the _beginning_ of a line:

First: NUMBER PERIOD SPACE TEXT  
Example: 10. Seven Samurai (1954)  
TEXT can be anything. It's just ignored. If a line matches this pattern, it will set NUMBER as the "number of seen films" value for this user. If it finds a larger number in one of the lines below that line, it will use that NUMBER instead.

Another pattern is: NUMBER PERIOD? DASH NUMBER2 PERIOD SPACE TEXT  
Example: 8-10. Shorts  
Example: 8.-10. Shorts  
TEXT is again ignored. ? means it's optional. In this pattern NUMBER2 is used as the "number of seen films" value.

To put it simply, the program will find the largest number in a post that matches one of the above three patterns and use that value as the "number of seen films" value. If it finds another number in a later post, it will replace the old value, _even if_ that value is smaller.