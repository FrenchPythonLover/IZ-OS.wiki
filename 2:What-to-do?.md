# What can we do?
For the moment, this is a very basic system. You have nothing installed on it except base utilities<br>
The available commands are:<br>
```
ls
echo 
cd
cls/clear
pm
delbin
lsbin
hello
```
so i'm going to explain what each command do.
## ls
This command list directories.<br>
**WARNING: unlike most OSes and due to python limitations, the root folder isn't `/`! It's `./` ! Keep that in mind before executing any command !**<br>
example use:<br>
`input: ls ./usr/`</br>
`Output: bin
lib
data`<br>
## echo
This allows the terminal to print any arguments the user submits
## cls/clear
This clears the terminal window<br>
## pm
The package manager for IZOS!
It can download files from the [Official IZOS apps repo](https://github.com/FrenchPythonLover/IZOSAPPS), or from a custom repo using the `-s` argument.<br>
Example use:<br>
`pm test`<br>
or<br>
`pm -s https://raw.githubusercontent.com/ExampleUser/ExampleRepo/ExampleBranch/ test`
## delbin
This progam deletes a previously installed package.<br>
Example use:<br>
`delbin test`<br>
**pm and delbin are protected from deleting !**
## lsbin
This only command can list all the programs on your system, as an alternative to <br>
`cd ./usr/bin/` and then `ls`<br>
## cd
Simple program to change directory<br>
## hello
This program is called HelloPy
It features some options to get info about the system.
## Next, head over to the API docs.