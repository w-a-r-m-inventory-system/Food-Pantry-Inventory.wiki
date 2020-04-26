# General Information

### Commentary extracted from the general channel.

jocassid 05/23/2019
Can someone recommend a library that can render a QR code (preferably in
SVG format)?]
***
Travis05/23/2019
For those who don't know, Melon Bread  is Rain, MidnitieOwl is Gene, jocassid is John C. shibye is Shelby, and deeppunster is Travis.
***
Travis05/27/2019
Hi  John. Please see my repository at https://github.com/deeppunster/play_qrcode/tree/master/work for demos of how to generate QR codes with current libraries.
GitHub
***
deeppunster/play_qrcode
Show how to generate QR codes from two different libraries. - deeppunster/play_qrcode
***
Travis05/27/2019
Hi everybody!
Harland and Gene (MidnightOwl) have agreed to be testers for our project.  Please help them get set up and working whenever they request assistance.
It would be nice if we could set up a work flow so that when a change is posted to the project, out testers could “vet” them so that if (e. g. I goof something up) they can have a chance to catch the mistake before it get propagated to every one else’s repository.
***
shlbye05/28/2019
https://pypi.org/project/qrcode/    @jocassid you have probably already seen this but here it is just in case.
PyPI
qrcode
QR Code image generator
***
Travis05/28/2019
Yup, Shelby,  this is one of the libraries demoed in the "play_qrcode" github repository noted above.  Thanks!
***
Travis05/31/2019
Hi Rain, I started to assign issue 53 to you (the bootstrap one) that we chatted about last Thursday, but GitHub wouldn't let me do it.  I checked your public repository and it is 12 commits behind.  Perhaps that is it?  When you get a chance to bring your public repository up to current, let me know and I will try again.  You can work on it whether it is assigned to you or not.  Perhaps you have to submit your first pull request before GitHub will let me assign tasks to you?
***
Melon Bread05/31/2019
@Travis 
I updated my fork and commented on the issue. Though you may be right in that it won't let you assign things to me untill I submit my first PR
***
Travis05/31/2019
Apparently that is the case.  It still does not allow me to assign you to the issue.
***
jocassid06/04/2019
do backticks format things as code?
***
Melon Bread06/04/2019
you need three
print('Hello, World!')
***
jocassid06/04/2019
sweet, thanks Rain
***
Melon Bread06/04/2019
put the file extetion of the source code right after the three backticks to get syntax highlighting
***
jocassid06/04/2019
The single backticks work for inline code formatting.  Triple tick for block.  SHIFT + ENTER to add newline to message (Note to Slack users: Slack uses ALT + ENTER)
Melon Bread06/04/2019
correct =]
***
jocassid06/04/2019
[For Harland and other Linux/MacOS users] How to add an alias in the bash shell  [default linux shell, I think it's the default in MacOS as well] to make it easier to run the FoodPantryInventory project.
1. This involves two files located in your home directory.  Your home directory will have a path like /home/john.  If you're working from the command line cd ~ will take you directly to it.
2. The two files are .bashrc and .bash_aliases.  In Unix-like operating systems filenames starting with a period are hidden.  If your using a GUI filemanager look for a "show hidden files" option in the menus.  Right clicking on the area where the files are displayed may also bring up this option.  If  you're working from the command line , commands like ls -a or ls -al will show files whether or not they have a hidden filename.
3.  The .bash_aliases file may or may not already exist.  Create one if necessary, don't forget the period at the start of the .bash_alias filename (the filename doesn't have a file extension like foo.txt make sure that you're text editor doesn't automatically add a a .txt extension to the filename
4.  Add a line similar to the following to your .bash_aliases.  I'll explain the parts of this in subsequent steps:

alias fpi='cd ~/Projects/FoodPantryInventory; source ../FoodPantryInventoryEnv/bin/activate; export DJANGO_SETTINGS_MODULE=FPIDjango.private.dev_settings'

5. The format for the alias command is :

alias NAME_OF_ALIAS='COMMAND_OR_COMMANDS_TO_RUN'

6. The alias command is built into the bash shell.  Typing help alias will bring up the help for the alias command.
7. To enter multiple commands on the same line separate the commands with a ; .  There are 3 commands in the alias: cd to the project directory, run source to activate the virtualenv, and export to  set the environment variable.
jocassid06/04/2019
8. cd ~/Projects/FoodPantryInventory  is the path to where my project directory is located.  ~ works as an abbreviation for my home directory (/home/john), so the unabbreviated path is /home/john/Projects/FoodPantryInventory.  You'll need to come up with the path to where you created your project directory.   You can use commands like ls ~/Projects to search within your home directory.
9. source ../FoodPantryInventoryEnv/bin/activate is the command to activate the virtualenv.  My virtualenv is set up in a directory /home/john/Projects/FoodPantryInventoryEnv which is sibling to my project directory /home/john/Projects/FoodPantryInventory.   If your project directory is the same directory as your virtualenv then this command will be a simple source  bin/activate.   The .. in source ../FoodPantryInventoryEnv/bin/activate refers to the parent directory /home/john/Projects in my case
10. export DJANGO_SETTINGS_MODULE=FPIDjango.private.dev_settings sets the environment variable.  From within the project directory [relative to] the path of my settings file is FPIDjango/private/dev_settings.py.  Drop the .py'and replacing the / with periods gives you a module name like you'd see in a Python import statement.  You'll need to set this according to your settings file
11. save the .bash_aliases file.
12. Open your .bashrc file [remember that it's a hidden filename]
13.  Look for a couple lines like this in your .bashrc file like this:

if [ -f ~/.bash_aliases ]; then
    . ~/.bash_aliases
fi

If those lines are already present you're good to go.  Skip to step 15
14.  If those lines aren't present add them to the end of your .bashrc file and save it.
15. Open a new terminal, type alias and hit ENTER.   Without any arguments, alias will just display all the aliases that have been set.
16. In the new terminal type fpi, your command prompt should look something like:

(FoodPantryInventoryEnv) john@ideapad-330:~/Projects/FoodPantryInventory$

17. To verify that the environment variable is set run env | grep DJANGO you should see something like:

DJANGO_SETTINGS_MODULE=FPIDjango.private.dev_settings

18.  You should now be able to run commands like ./manage.py shell
19.  Changes to .bash_aliases or .bashrc don't take effect until a new shell is opened.  That's why I had you open a new terminal window.  You'll want to close the old terminal window.
***
Travis06/09/2019
Hi everybody!  I finally found out why I and others couldn't use the logging that John set up for us.  I will be pushing a PL up  that will fix it for the rest of us.  This will be helpful to all because we can start adding log messages to our code which will help our testing, etc.
I just accepted the pull requests from John (which fleshed out the test scan) and Rain (which corrected and expanded the documentation needed for new contributors).  Thanks for the updates!
jocassid06/09/2019
Are box numbers going to be stored in the database with the "box" prefix i.e. "box0001"?  On a side note how many digits are there going to be in a box number?
jocassid06/12/2019
Travis answered the question about box number.  Box number have 5 digits and are stored with the BOX prefix i.e. 'BOX12345'
jocassid06/12/2019
I'm adding beautifulsoup4 to the requirements.  It's a library for extracting data from webpages and is handy for testing.  The PYPI page for it is: https://pypi.org/project/beautifulsoup4/
PyPI
beautifulsoup4
Screen-scraping library
Travis06/12/2019
Thanks for keeping us informed.
I have added a branch called "dev" to the main repository.  Its purpose is to accept pull requests there first.  Once our testers have vetted the change, it can then be merged into master.  I will explain in more detail at our next meeting.  I will also create documentation about the process so it will be permanently available.  Hopefully it will be ready by the next meeting.
Travis06/19/2019
John, at the meeting Tuesday you proposed another table to record "skids" or "pallets" of boxes.  At first (as is my tendency), I was not excited about it due to their being no labels on the skids.  However, as I thought about it more, I got more and more enthused about having a table called Location (perhaps).  It would offer these advantages:
*  Having a location record could include the row, bin, and tier as the combined location designator; which would eliminate needing to have row, bin, and tier tables.
* it reduces the interactions from three picks to one.
*  It lets WARM add locations in the QC room later without having to "shoehorn" them into the row/bin/tier nomenclature.
The skids don't have to be labelled, the boxes can just be marked with the location they are going to be put in.
*  Boxes can be moved individually or by a GUI function to move all boxes from one location to another.
*  No extra code needs to handle adding multiple boxes to the same location.
If you - and, of course, the others agree, you and I can discuss what schema changes should be made to minimize the code changes to make this happen.
Everybody, please add your comments here by Sunday midnight.  If no one objects by then, John and I will move forward with this change.
jocassid06/19/2019
*  I was thinking of something like a Location table when I asked the question a while back as to whether the warehouse was "perfectly rectangular" (i.e. all the rows have the same number of bins and all the bins have the same number of tiers). The table would have foreign keys to the Row, Bin, and Tier and would allow the system to do validations such as "row 1 only has 2 bins". Adding a location name column to such a table would allow locations such as "QC room 1", "QC room 2" to be added (these records would have nulls for the row, bin, and tier location).
*  When you mentioned reducing the interactions from three picks to one are you thinking of placing all 216 locations in a single <select> element? (4 rows x 9 bins x 6 tiers)
jocassid06/19/2019
*  I think having Row, Bin, and Tier tables would simplify the code base.  Right now I have to go through some gyrations to extract list of values for the ChoiceFields in the form [actually most are TypedChoiceFields at present].
Travis06/19/2019
Yes, let's add them when we add the location table.
Off the top of my head, the fields in the location table could be: id, short identifier, description, row(fk), bin(fk), tier(fk), available (bool).
Perhaps another character field or fk indicating warehouse, QC room, pantry, etc.
jocassid06/19/2019
FYI: On defining Models [Tables].  You don't need to explicitly define an id field.  Django will automatically add one.
If you add a Room table then rooms can be added/edited as needed.
Travis06/19/2019
Agreed.  Django will add the id.  By explicitly defining it, it reminds me that I need to use that field for all foreign keys.  Django doesn't need me to add it -- I need it.  :smiley:
Room sounds like a good name for that table.
jocassid06/19/2019
OK.  So question to ponder :  As Boxes are being stacked on a pallet what is their location?
Travis06/19/2019
There are at least three circumstances when a box can be checked in.  (I will type it up offline, then paste it here once I am satisfied with the wording.)
Travis06/19/2019
There are at least three circumstances when a box can be checked in.

* An individual box has been filled and sealed.  It needs a home.

    * The box will be taken around the warehouse until an empty spot is 
      found.  The box will then be placed there and checked in with that
      location.

* An empty pallet is about to be filled.

    * A location will be chosen.  Then each box will be checked in to
      that location and put on the pallet.  When the pallet is full or 
      there are no more boxes to put on it, the pallet will be put in 
      that location.

* A pallet has been filled with sealed boxes and the pallet needs a home.

    * A location will be chosen.  Then each box on the pallet will be 
      checked in to that location.  When all the boxes on the pallet have 
      have been checked in, the pallet will be put in that location.
Hopefully I haven't forgotten a situation.  If I have, please let me know.
shlbye06/25/2019
What about situations where a box is partially filled, or are those never checked in?
Travis06/27/2019
Good question.  If a box is sealed -- even if it is only partially filled -- it is still checked in.  Yes, the number of cans will be off by more than the usual, but it is still checked in so we know what is in the box, when it expires, and where it is located.  The number of cans/boxes/bags/etc. is only approximate anyway.
John, I pushed an update to my public repository (https://github.com/deeppunster/Food-Pantry-Inventory) on the branch AddNewTables that has tables for Row, Bin, Tier, Location, and Profile in fpibin/models.py.  makemigrations picks up Location and Profile, but refuses to acknowledge the tables LocRow, LocBin, and LocTier.  I can't see why it chokes, can you?  What am I doing incorrectly?
jocassid06/27/2019
I commented out Location thinking maybe we need Row, Bin, and Tier in place before we can create Location table.  My migration managed to pick up Profile.  Scratching my head as to why it isn't picking up Row, Bin, and Tier.
Travis06/28/2019
So everyone else will know what I did wrong, I put a comma after the value for app_label. (e.g. app_label = 'fpiweb',). the comma changed the type of the value from a string to a tuple.  Django didn't report an error; it just ignores the whole model definition.  Thanks John for figuring this out!
jocassid07/02/2019
I've got some production errors to fix at work and won't be able to make it to the meeting today.
Travis07/05/2019
Shelby requested that I make notes of what I am working on.so here is my recent activity.
Travis07/05/2019
Agreed with John that we need to convert the row, bin and tier from records in constraints to full tables of their own.  As noted above, I struggled with getting Django to accept them as valid models,  Also added a table called Location to contain a list of all possible locations (e.g. Row 01 Bin 01 Tier A1) .
Started writing a program that would fill the Row, Bin, Tier and Location  tables with data.  Thought it should take a few hours.  Turns out it took a few days to figure out how to twist SQLAlchemy's tail to get it to do what I wanted.  I just finished it, ran it successfully, used manage.py to dump the tables in json format so it can be used to either load data into other folks personal databases and as fixture data for testing.
Now I plan to return to figuring out how to make the constraint web pages validate the data for adds and edits.  Hopefully, John has provided enough examples that I can complete this more quickly than before (when I failed).
Travis07/06/2019
The latest merged pull request to the dev branch requires a migration to run properly.
shlbye07/07/2019
So is SQL Alchemy like a framework for SQL? I am reading stuff on it and I can't really tell what you do with it... I know it gives multiple ways of interacting with a database.
jocassid07/08/2019
I think Travis might of been thinking of the Django ORM instead of SQL Alchemy.
Travis07/09/2019
Yes, the Django application uses the Django ORM to access the database.  However, the standalone programs (in the Standalone Tools subdirectory) use SQLAlchemy to access the database.
Travis07/09/2019
John, I figured out how to get my validation working for the constraint add/edit.  However, the web page is mandating that every field be filled in.  If not, it highlights the field in red and will not let me submit successfully.  How do I tell bootstrap that a field is optional?  If this is easily explained, and you have time, please let me know.  If not, I will wait until we can get time together (and work on something else in the mean time).
jallman112
 just slid into the server.
07/14/2019
Jeff07/14/2019
Hey everyone! Jeff here. I was hoping to jump in and contribute. Cloned the repo and have Django up and running. Looking through the code now
Travis07/14/2019
Hi Jeff!  Welcome to the group!  Will you be able to join us Monday (tomorrow/today) at City Barbeque in Westerville at 6:00 pm or so?
Jeff07/14/2019
Can't tomorrow, I'm on kid duty. Do you meet weekly, monthly?
Travis07/14/2019
I did some more digging and figured out how to make the field optional on the Constraint Edit page.  It was't a bootstrap problem at all.  Instead, I had to change a parameter in the forms.py file.  Now that I got the Constraint table handling worked out (in a play copy of the repository), I need to merge that into my private repository so I can push it up to the main.  I will try to get that done by Tuesday at the latest.
Travis07/15/2019
All my changes (and others) are merged into the dev branch on the main repository.  if I goofed on the merge, please let me know so I can fix it.  :sunglasses:
shlbye07/15/2019
Noice
@Jeff  see the meetings channel. We meet 6:30 pm weekly
Travis07/18/2019
I have added code (to a private area on my own computer) to manage the bin table.  I will push this up to the main repository -- under the dev branch -- in the next day or so.
Travis07/21/2019
Code has been added to the dev branch to manage the row, bin and tier tables.  All maintenance pages have been move to a separate maintenance page showing a menu of maintenance options.  This menu (page) will eventually require a certain role for users to get to.  Please bring it down and check it out for flaws, etc.
Travis07/22/2019
My next task is working up some pages that will allow someone to manually add boxes to a pallet.  This is not to replace John's work which I expect to be the default workflow.  This, however, will allow someone with a tablet or a phone without a camera to still deal checkin a pallet of boxes.
Jeff07/25/2019
Is anyone going to PyOhio this weekend? Want to work on this during the sprints, or would you rather socialize and try other projects out?
Travis07/31/2019
FYI, PyCharm 2019.2 is now out.  I didn't notice anything that would be specifically helpful for our project so there is probably no rush to upgrade.
Jeff08/05/2019
I can be reached at jallman112@gmail.com
shlbye08/05/2019
and yes, we are going to PyOhio.
Jeff08/05/2019
:joy:
Everyone welcome 
venkat
!
08/13/2019
Travis08/14/2019
Hi Venkat!  Welcome to the group.  Do you have your repository fork set up?  If so, great!  If you need help, please let us know.
Travis09/12/2019
A number of changes have been  added to the project.

Jeff provided a PR to allow manage.py to include any pytest tests that are coded in the tests directory.  Thanks Jeff!

The master branch of the main repository has been brought up to the current working code base.  It no longer barfs when "fpiweb" is not included in the URL, among many other changes.  The requirements.txt file points to the most current versions of libraries as of today.

The dev branch has also been updated with all the changes applied to the master branch.  In addition, the dev branch now includes a subdirectory called support under the fpiweb directory.  It contains a program for updating the activity table whenever a box is added, moved, or consumed.  It also includes a test program for it in the tests directory.  The data in the fixtures directory has been updated to allow the tests to run.

Note - the code for managing the activity table is complete.  However, the tests only cover the "happy paths" so far.  More tests - and data to support it - need to be added for complete code coverage.
BTW, there are some model changes in the new dev code so it will be necessary to run manage.py migrate to update your database schema before using or testing dev.
Welcome, 
stasis098
. We hope you brought pizza.
10/12/2019
Travis10/20/2019
The dev branch of the main repository has been updated with code from John C. and Travis R.  It has also had the code coverage support supplied by Jeff A. added.  Thanks Jeff and John!
After pulling down the changes to dev from the main repository, be sure to update your libraries to include the code coverage support and to run manage.py migrate to update your database schema.   If you have any problems please let me know (when you are done cursing me out).
Travis10/24/2019
Several PL's  to the dev branch of the main repository from John C. has been approved  to allow using a camera to scan for QR code images.  You will need to install a tool called "zbar" for it to work.  For systems using HomeBrew, use "brew install zbar".  For Linux systems, you may need to use "sudo apt-get install zbar-tools" to install it.  However you acquire it, "zbarimg" needs to be in your path for the inventory system to use.

Please pull this down into your local repo at your earliest convenience and  try it out.
Jeff has submitted some PL's to provide code coverage statistics during testing.  To see the results, run "manage.py test" or "pytest" from the command line and look at ./htmlcov/index.html.
Thanks to both for their significant contributions!
Travis12/30/2019
I have just updated the requirements file for both master and dev in the main repository to eliminate a vulnerability Django.  They are both now set to 2.2.9.  I do not plan to update to Django 3.x until I have tested it and made any necessary changes.  Hopefully that will be later this week -- but no promises.  :sunglasses:
(That should be: eliminate a vulnerabiliy in the older version of Django.)  Sorry about that.
Travis01/17/2020
There is a new migration file to be applied to your database schema.  Please update your local repository and apply it.  When successful, push it up to your public repository to bring it up to date as well.
Travis01/17/2020
BTW, my public repo was hopelessly out of sync.  John and I worked out how to force it to get back in shape.  If your public repo has gone wild on you, I can help you get it corralled again.  :sunglasses:
Travis01/18/2020
There is a new change to dev in the master repository.  It contains the beginning of having all Box database changes restricted to one class in support/BoxManagement.py.  There is associated documentation in docs/source/DevDocs/Box Management.rst.  Please let me know if you have any questions.
Travis01/19/2020
Dev has now been updated so all current code documentation is captured. After your local repository has been updated, run the mkdev script in the root directory to update your Sphinx documentation.  To see it open ./docs/build/html/index.html in your favorite browser.
Welcome, 
dmcalloway
. We hope you brought pizza.
01/26/2020
dmcalloway01/26/2020
Hello all
Jeff01/26/2020
How you doing, Damien?
shlbye02/03/2020
Fun Fact: if you want to pull down just the dev branch (which you should) the command is git clone -b dev https://github.com/w-a-r-m-inventory-system/Food-Pantry-Inventory.git;
Travis02/25/2020
Some exciting news!  John has added another pull request that completes the pallet processing with scanned QR codes, responsive screens, etc. to add a lot of good GUI to the app.  This is all in the dev branch of the main repository so far.  Hopefully a few loose ends can be resolved so this can become our new master.
Travis02/27/2020
More news!  I have just pushed a lot of code into the main repository to allow manual box management.  I believe it also contains a migration that will let John C's code to work fully.  Please update your dev branch if you have time before our Thurday meeting (Feb. 27).
With these changes we are very close to reaching MVP and having something to demo to WARM.
shlbye03/01/2020
Do you have a day set for the mvp yet?
Travis03/01/2020
I plan to demo the MBP to Chad (the Distribution Manager) tomorrow if I solve the user permissions problem tonight.
Travis03/03/2020
Chad was not in on Monday so I will have to demo the app to him at some later date.
The dev code has been migrated to master in the main repository.  I apologize for not migrating the code much sooner.  I delayed until we had a working system.  In the future, this will be done far more frequently.
AmyH
 is here.
03/19/2020
babarehner
 joined the party.
03/20/2020
Travis03/23/2020
Hi Mike how are you doing tonight?
babarehner03/23/2020
I'm waiting for the meeting. Have been ill with flu like symptoms, no testing available, doctor told me to stay home.
How about you?
Travis03/23/2020
I have been staying at home mostly, myself.  I don't have any cold or flu symptoms -- and don't want to get any.:sunglasses:
Switching to the general voice channel
babarehner03/23/2020
Thinking the best form of documentation for users would be a video
shlbye03/23/2020
I like the video idea
are you guys connected to something other than the voice channel
I cant see anything
I cant hear anything anymore
shlbye03/23/2020
yep, have to be in the app, not browser, to see screen sharing
thankfully you can download the discord app onto anything
shlbye03/23/2020
I think my wifi is bad but travis is cutting out really bad, so that's why you wont hear me respond
babarehner03/23/2020
https://www.atlassian.com/git/tutorials  good tutorial using git- also has a rebase vs merge section
Atlassian
Git Tutorials and Training | Atlassian Git Tutorial
Learn the basics of Git through this comprehensive Git training. Branching, pull requests, merging and more are covered in the Atlassian Git tutorial.
Travis03/23/2020
Hi John, please join us on the voice channel.  Mike is currently showing his screen
jocassid03/23/2020
Will try to.
Got an awaiting endpoint message when attempting to connect.
Were you able to here me?
babarehner03/23/2020
unable to hear you John
jocassid03/23/2020
Travis, have you done the demo at warm?
later everyone
shlbye03/24/2020
I can't speak for him completely but I think no
Travis04/03/2020
https://docs.docker.com/compose/django/
Docker Documentation
Quickstart: Compose and Django
This quick-start guide demonstrates how to use Docker Compose to set up and run a simple Django/PostgreSQL app. Before starting, install Compose. Define the project components For this project, you...

Travis04/04/2020
I'm here, I heard you. Can you not hear me?
shlbye04/04/2020
I guess not
Travis04/04/2020
Command sequence...
mkdir discord
mv <tar file> discord
cd discord
tar -xvf <tar file>
should result in a directory tree under the discord directory
dmcalloway04/04/2020
sudo mv Discord /usr/local/bin
sudo pacman -S flatpak
flatpak install flathub com.discordapp.Discord
----
sudo pacman -Syu flatpak
sudo pacman -R midori
sudo pacman -R zeitgeist
sudo pacman -Syu lynx
Travis04/04/2020
set autoindent
set columns=120
set hlsearch
set ignorecase
set incsearch
set number
set report=1
set ruler
set shiftwidth=4
set showmatch
set showmode
set tabstop=4
put in a file called .vimrc
in home directory
Travis04/04/2020
Shelby, did you fall asleep?
shlbye04/04/2020
almost - I am watching I am just muted
This is past my bash knowledge so I ave been working on learning bash
I porbably will leave now - let me know if you need anything. I will keep discord open.
Travis04/04/2020
Sequence:
initdb -- initialize cluster and set superuser
pg_ctl start -- starts postgresql server for the cluster
createdb warm  -- creates the database for the app
now Django can start
Travis04/04/2020
load warm database with (schema) and data
Chad
 just landed.
04/06/2020
Travis04/09/2020
hi Mike