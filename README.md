## Step-By-Step Recipe for creating a new working project environment 

First, you want to have the Github repository that you want to work with in your account by either forking an existing repository or creating a new one. 

Next, you want to click the green code button and switch the tab to codespaces and create a new one. 

Then, go onto VS code and make sure that you've downloaded the codespace extension and are logged into your Github account. If that isn't done, do it now. 

Then, go to the codespace extension and click the codespace for the project you're working on. 
Once you do this, you should see the layout of the project on the side and can look at and edit the files. 

Create a new file by hitting the plus file button in the explorer tab and edit the new or existing files as needed. 

Next, open a new terminal, type and run 

python3 -m venv .venv 

and then type and run 

source .venv/bin/activate 

to get a virtual environment up and running. The virtual environment allows you to install specific versions of packages in a space that's dedicated to the project. 

On that note, it's important for the repository to include a requirements.txt so that the necessary packages for the project can be easily installed. If there's no requirements.txt file,
you can create it by typing nano requirements.txt in the terminal and type the necessary packages and versions there. To install the packages in requirements.txt, type 
pip install -r requirements.txt into the terminal and run it. This goes through the file line by line, running pip install on each line. To add a new line in the requirements.txt file 
after it's created, run 

echo 'new requirement' >> requirements.txt

in the terrminal. Make sure that you commit all of your changes to GitHub by going to the Source Control option on the side of VS code, enter a message for the commit, and click commit. 
This pushes all of your changes back to the repository in GitHub. 

Now you've made a new working project environment and can use it to work on your project! 
