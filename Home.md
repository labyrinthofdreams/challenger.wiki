Welcome to the challenger wiki!

On this page I will guide you through the script setup step-by-step.

1) Go to the releases page and download the latest Windows executable: https://github.com/labyrinthofdreams/challenger/releases  
2) Install the program  
3) Go to the program installation directory (C:\Program Files (x86)\Challenger)  
4) Open config.ini in a text editor  
5) Fill the missing values. Let's see what they mean:  

### url

This is a URL to the forum. It must be in the following format:

http://s15.zetaboards.com/example/

You can simply copy-paste this URL and replace 'example' with your forum name

### username

This is your username!

### password

This is your password!

### debug

This setting has two possible values: on / off

If the value is **off** the script won't update the forum, it won't save any configuration data, and it will output the rendered template to command line. This may be useful if you first want to see if the script works.

### longdelay / shortdelay

The program scans a _list_ of threads. When a thread has been scanned, the script needs to (or should) wait a little before making another request. The short delay is the number of seconds between each request. If the last post in the list has been reached, long delay will be used as delay. If the script doesn't find any new posts in a thread and if the list has not been processed all the way, the script will skip the short delay value and go straight to the next thread.

The default values are reasonable and there's really no need to change them.

