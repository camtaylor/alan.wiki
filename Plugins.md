### Supported Languages

***
* Python
* Ruby
* Bash
* Perl
* C++
* Java
* AppleScript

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