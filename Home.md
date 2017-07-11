Welcome to the kickstarter wiki!

# INSTRUCTIONS TO USE GIT HUB

## I. To start New repository
  1. create a new Repository ( project) on www.github.com
  2. Download that folder to your local computer. To do this:

     A. Open application:
        WINDOWS: use "CMD" opdracht prompt
        MAC: use "Terminal" on Mac

     B. Navigate to the folder where you want to store the repository by using
        ls = to show the list of files in a folder
        cd and cd.. to move to the next folder or the previous onenb

     c. git clone https://github.com/<reporsitoryname>.git  
        you can copy the link, to copy the repository local
        this will pull all information in. 

d/ git status ( you have an untracket file => Github doesnt know the file exists)
e/ git add <Filename>.<extension>
f/ git commmit -m "<message body>" -- this commits the new file to github and adds a message
    #it is still not on the github website , you still need to push it
g/ git push   #This will push the files from the computer to Github

## II. Add a new file:
    A. **git add <Filename>.<extension>**
    B. **git commmit -m "<message body>"**  #This commits the new file to github and adds a message
    C. **git push**        #This will push the files from the computer to Github


## III. To update your local file again with the latest changes online:
    use command: git pull
