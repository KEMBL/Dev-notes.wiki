# How to start working with Sourcetree

1) Download [Sourcetree](https://www.sourcetreeapp.com) for GIT works

2) Take a link to the desired repository from GIT page interface; it looks like 

https://github.com/KEMBL/tests-multithreading.git

and resides under button **Clone or Download**

3) Start SourceTree and go to menu File / Clone / New

4) Insert 

	a) the link from 2) to the Source Path / URL field

	b) Destination path - select folder on your computer where new repository will reside, better on SSD device

	c) Add a name for your new Repo it is just a local name only for your understanding of what is inside

	d) Press Clone button

5) After repo cloned you will have a new tab in Sorcetree with a name from unit 4.c)

6) At the first time, you will found yourself in the **Master** branch

7) Press Git-flow button at the top left corner. At the first time, it shows a popup, say OK as it is the default settings. Next times it will ask what you re going to do - Feature, Bug, etc., usually you need to hit button Feature. 

Repository cloning ended.

## Adding Feature

1) In Sourcetree Press Git-flow button at the top left corner. Hit button Ferature, enter clear feature name. You can check existing feature names in Remotes / origin / feature and introduce your own feature name. 

lets say it will be: 1811_requerst_products_group_list_by_shop_api

here 18 is the current year, and 11 is the current month, later itallows to destinguish more easyly between existing branches

2) After Hit OK Git-flow will make new branch with feature name and switch current dew enviroment into that branch

3) Now you can open your IDE and load rpoject from repository folder, add changes, test and eventually implement required thing.

4) After everyting is implemented open Sourcetree, go to your repository tab / File Status. Here you will seechanged files. Inspect your changes, rollback useless changes. 

5) Add comment what was changed and why, try to be informative

6) Hit button Select All (or you can select just several files) and hit Commit button. From now your changes will be saved in your **local** GIT repository.

7) Now you can continue implementation and have your new changes saved in your local repo or you can PUSH changes to the server side repo, such the way changes will be availible for other devs around the globe

Ok. Feature branch is pushed

## Pull reuest

Usually contributors can write features but they cannot merge them to Development branch. It does only project owner after review of changes, probably he will ask you to change something in your code as he knows better how project should be written









