Ran ps in Linux terminal to see current running processes. I only saw 2:
The ps command itself and the zsh process because I was running a terminal.

Ran ps aux to dig deeper showing all processes including root running processes.

I then ran Metasploit in the terminal and opened up a second terminal and ran top.

Running top I found an apache2 process with PID 2367 that I targeted. 

I then set the nice priority using sudo renice 19 2367 command to set PID 2367 
with a score of +19 effectively giving less priority to the process.

I then used the kill -sigterm pid 2367 command to kill the process but not with force as to kill a zombie process.
