# Day - 3

## LINUX

Linux is an operating system that manages a computers hardware and software and allows you to run applications and perform tasks.

linux terminal

linux terminal is used to communicate with the Linux operating system by typing commands insted of clicking buttons and icons with mouse you type command to tell computer what to do 

linux has two interfaces 

1 - GUI = graphical user interface 

like buttons , icons , in this user can communicate easyly with computer 

2 - CLI = comand line interface 

like communicate with computer with typing comands 

kurnel = kurnel is core part of the linux operating system it acts as a bridge between computer hardware and the software

it is used to manage the memory and sheduling the devises and appllications 

WSL - windows subsystem for linux 

It is a feature in windows that allows you to run a linux inside your windows computer without installing linux as your main operating system 

Ubuntu - it is the one version of linux called as distributions 

ubuntu is the linux based operating system runs in the windows by using wsl  and it is designed for beginers and programmers easy to use 

in simple words 

linux = engine

ubantu = it is the complet car around the engin 

windows = a another car with differnt engine and feauters 

WSL = a way to use the ubunt car inside the windows car garage 

### commands

in ubuntu we use terminal comands to interact with the computer , manages or creating the files and folders 

1 ) pwd — print work directory = shows the current location of the folder where you working 

2 ) ls — list = shows the files and folders inside the current working directory 

3 ) cd — change directory = used to move one folder to another 

example = cd foldername — moves inside the folder name 

                    cd .. = go back to one folder 

                    cd /  = go back to root directory

                    cd ~ = go to the home directory 

4 ) mkdir — make directory = used to create new folder 

touch = it is used to create files in the folder 

5 ) rm — remove = used to delet the files or folders 

6 ) cp — copy = used to copy the files and folders from one location to other 

7 ) mv — move or rename = moves the files or folders to another location or changing the name of the folders or files 

cat, less, head, tail, grep these ubuntu commands are used to read the files and serch the informaton inside the files 

1 ) cat — used to display the content of the file  in the terminal directly , cat is also used to create a file and enter new text and also used to combine two files  

2 )  less — opens a file for reading without displaying everything at once , displays page by page , press space to move next page , press b to go previous page , press q to quite from the file , use arrow marks to move line by line 

3 )  / word = used to serch the word in the page 

4 ) head = displays the first lines of the file 

5 ) tail = displays the last lines of the file 

6 ) grep = finds lines that contain a specific word mensioned in the command 

in simple words 

cat = display entire file 

less  = read the file page by page 

head = looking at the begining 

tail = looking at the end 

grep = search for something inside it 

### file permissions and chmod basics

file permissions controls the who can read , modify or executes the file or folder 

why linux use permissions 

linux uses permissions to protect files from unauthorized access or changes

what are file permissions 

every file or directory in linux has permissions that decide what users can do with it 

1 ) read =read or view the file 

symbol = r

2 ) write = to modify or edit the file 

symbol = w

3 )  execute = to run the file as a program

symbol = x

in simple words 

if we have a python file 

r -  you can read the code 

w -  you can modify the code 

x - you can execute the script 

how the linux get these permissions 

linux devides useers into 3 categories 

1 ) user ( owner ) = the owner of the file 

symbol = u

2 ) group = the group of users who belongs to this file

symbol = g 

3 ) others = all other users 

symbol = o

4 ) all = everyone ( owner , group , others ) 

symbol = a 

you can use symbols to give the permissions 

understanding how the permisissions given using symbols 

how you give the permission comands in the terminal 

syntax

  file name    - owner permissions → group permissions → others permissions 

it has 10 characters 

for example 

-rwxrwxrwx = in this every one has  full acess

 -rwxrw-r- - = in this 

owner has full acess

group has permissions to read and modify

others can have permissions to read only

what is chmod 

chomd is a linux command used to change the permissions of the file or directory 

syntax of the chomod command 

chmod permission filename 

example =  chmod  + x  new.file

this adds the execution permission to the file new.file

example = chmod  - w  new.file 

this removes the write permissions from every one 

you can change the permissions using symbols 

  +  = used to add permissions 

   -  = used to remove the permissions

   =  = set the specified permissions 

example 

chmod  u+w notes.txt    → gives permission to owner to write 

chmod  g - w  notes.txt    → removes the permission group members can modify 

chmod u = rw notes.txt    → gives the owner read and write only 

  

commands using numaric values 

read ( r ) =  4

write ( w )  = 2 

execute  ( x )  = 1

no permission ( - )  = 0 

you can the numeric values together to create a permission value 

   - - -    - 0

   rwx     = 4 + 2 + 1   = 7       - owner  = read write execute

   r - x     = 4 + 0 + 1   = 5       - grop    =  read and execute 

   r - -     = 4 + 0 + 0 =  4         - others     = only read 1 

together 

 754  = rwxr-xr- - 

to check the file permissions use  [  ls  -l ]