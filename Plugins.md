### Supported Languages

***
* Python
* Ruby
* Bash
* Perl
* C++
* Java
* AppleScript
* Javascript (via Node.js)

***
### Plugin Philosophy

Alan plugins should be programs that can be executed at the terminal independently of alan. What alan is useful for is starting these programs and allowing the user to control the programs with voice commands and/or listen to the programs output. To explain how to develop plugins we are going to examine a plugin to control a roku streaming media player.


### Directory Structure

Your plugin should have a directory that contains the main program of your plugin. This directory will be inserted into the plugins directory in alan. In the roku example (directory structure below), roku.sh is the main program and keyphrase.list is a special file we will talk about in a bit.

```
alan
     
 +-- plugins
    +-- roku
            +--keyphrase.list
            +--roku.sh
```

### Communicating With Alan

Your plugin program can communicate with alan through stdin and stdout. Simply use your language's methods of reading and writing to stdin and stdout and you are set. For example, in python that could be the "print" statement for stdout and the "raw_input()" statement for stdin. You can embed commands in your stdout/print statements to instruct alan to do something. 

#### Alan Commands


:speak: 

Alan will speak the line when he encounters this command.

:listen:

Alan will start the listen() function to receive input from the user. 
Your program should print this before you try and read from stdin if you want alan to get the users input.


Here is an example of how to use :speak: and :listen: in bash from the roku plugin

```bash
echo "The roku ip is " $ROKU_IP
echo ":speak: Successfully connected to your Roku"
echo ":listen:"
read CONTROLLER
```
In the first line, the roku ip address is printed to the console but is not spoken by alan becase the :speak: command is not present. The next line "Successfully connected... " is spoken by alan because :speak: is present in the command. The third line demonstrates the use of :listen: which tells alan it needs to provide input from the user. As seen existing programs can easily be used with alan as long as lines that you want alan to speak include the :speak: command.

:release:

Plugins that need to run in the background can use the :release: command. This will allow the plugin to be run in the background and will return the user to the main IO loop of alan. An example would be a plugin that runs in the background and checks an email account for new emails every five minutes. 

:notify:

Plugins that have pushed to the background using :release: can communicate messages back to the foreground using the :notify: command. This will tell alan to :speak: the string from the background. In the email plugin example mentioned above you would use :notify: to notify the user if they received a new email.

### keyphrase.list

This file was mentioned earlier as it is one of the two files in the roku directory along with roku.sh which is the bash script. The first thing to make clear is that **your plugin does not have to have a keyphrase.list** this is very important. You only need a keyphrase.list if your plugin needs quick commands that are very simple. The commands should really be 3 words max.In the case of the roku, we want to say left and for the roku to move quickly to the left or right and we don't want to wait for the lag of the network. If you insert a keyphrase.list CMU pocketsphinx will be used instead of making a request to google's servers when alan is listening. CMU pocketsphinx is fast as it is run locally but it is not very accurate and cannot parse full sentences very well.

The following is the keyphrase.list in the roku plugin.

```
down/1e-1/
left/1e-2/
right/1e-2/
play/1e-2/
select/1e-2/
return home/1e-10/
go up/1e-10/
exit/1e-5/
```
Let's take a look at line one. "down" is the keyphrase and the /1e-1/ is the threshold for a match. /1e-1/ is a low threshold and /1e-2/ is a 1 step higher and so on. Therefore /1e-1/ will be an easier match than /1e-2/. The command "return home" has the highest threshold at /1e-10/. If PS(PocketSphinx) matches one of these phrases it will send that phrase to your plugin. You should play around with the threshold values because sometimes some phrases are matched more often than others. 

Also, as an aside a short word like up will get a lot of false positives so try and append another word to them to limit the unwanted matches.

One more thing do not add a blank keyphrase.list. **If you are not using keyphrases the file should not exist in your plugin directory**.

### roku.sh source code

I'm not going to walk through what the code does but you can observe how it reads input and can be run on its own without alan. Alan is about convenience! It will not dramatically change the functionality of your code.
```bash
#!/usr/bin/env bash

# This is a plugin for controlling a roku device from alan.


# List ip addresses on local network
IP_LIST=$(arp -a | tail -r | grep -Eo '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}')
# tail -r only works on bsd. replace with tac for gnu
if [[ -z $IP_LIST ]]; then
IP_LIST=$(arp -a | tac | grep -Eo '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}')
fi
echo ":speak:Finding and connecting to your Roku."
# Walk IP addresses and check port 8060
for IP in $IP_LIST; do
  echo $IP
  # Check if the port is open to identify roku.
  STATUS=$(nc -v -z $IP 8060 &> /dev/null && echo "Online" || echo "Offline")
  if [ "$STATUS" == "Online" ]; then
        ROKU_IP=$IP
        break
  fi
done
# Check if ROKU_IP has been found.
if [[ $ROKU_IP ]] ; then
  echo "The roku ip is " $ROKU_IP
  echo ":speak: Successfully connected to your Roku"
  echo ":listen:"
  read CONTROLLER
  while [[ $CONTROLLER && "$CONTROLLER" != "exit" ]]
  do
    # Fixed an issue where multiple params were passed. Take last param only
    CONTROLLER=$(echo $CONTROLLER | awk {'print $NF'})
    curl -d "" -s $ROKU_IP:8060/keypress/$CONTROLLER
    echo $CONTROLLER
    read CONTROLLER
  done
  echo $CONTROLLER
else
  echo ":speak:Could not connect to your Roku."
fi
```