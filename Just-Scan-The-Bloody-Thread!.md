# Just Scan The Bloody Thread!

Open config.ini and set these values:

url = https://forum.icmforum.com/  
username = YOURUSERNAMEHERE  
password = YOURPASSWORDHERE

debug = on/off

threadid = 1234567

You can find the thread id by opening the thread and copying the number after t= in the URL. If you can't see it, click the thread title link above posts.

Then go to template directory and open thread0.html in a text editor and copy/paste this:

> {% for entry in thread.users %}  
> {{ entry.seen -}} - {{ entry.username }}  
> {% endfor %}

Save

Then go to command line (Windows key + R), type `cmd` and OK, then type `cd "C:\Program Files (x86)\Challenger"`, hit Enter, and type `main` and Enter.

Done!