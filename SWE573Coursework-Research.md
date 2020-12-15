# Welcome to the swe573-coursework research wiki!

## Research :

This page will be used for 2 purposes(for now there are 2,this might be configured later):
1. To deliver general information to others while improving the author's conceptual/general understanding about what has been studied. 
1. To keep certain details which are easy to forget but still useful in many times; such as GitBash commands , Wikidata SPARQL queries etc.

### 1- git/github : 
Until now , I've used github for a single purpose : to commit and push within an IDE(which is IntelliJ). I did not have a general idea of what version control is in detail . After taking gitHub's tutorials and a fast-paced course in Udemy , I believe I have a certain understanding of what version control is , and how to use git effectively with it's properties such as :
* What are branches and why we need them? Why it is the best practice to deploy your ,e.g. features , in a branch other than master/origin/main.
* What are merge and rebase ,and how to use them appropriately 
* Rebasing, stashing , tagging etc.  

GitBash CL for branching and merging : 
* git merge branch_name, for instance ; if we are currently in master , the branch_name will merge into master .   
* git merge branch_name --no-ff , commiting with a message which can be edited through default text editor(for me , i assigned it as notepad++).
* git branch new_branch , creates a new branch .    
* git checkout branch_name , switches the current branch to branch_name .  
* git checkout -b branch_name , creates and switches to branch_name.  
* git branch -d branch_name , deletes the branch .   
* git rebase --abort , aborts the rebasing operation in order to resolving conflicts in another way , this can be used when too many complications occured while doing rebasing.    
* Fetching vs Pulling : Fetching for comparing data in remote and local without integrating the remote into the local , while pulling involves a merge remote into our local . 
* Stashing : Sometimes we are in a situation where our working directory is not ready to be committed , but we want to switch our branch to work something else . Stashing is related to this situation . Stashing takes the "dirty" stage , and saves it on a stack of unfinished changes so we can reapply them at any time ( and in any branch )    
* git stash , git stash apply , git stash drop      
Ongoing...
### 2- Wikidata :  
Wikidata toolkit for Java : https://github.com/Wikidata/Wikidata-Toolkit   
A query example for cats:  
SELECT ?item ?itemLabel  
WHERE   
{  
  ?item wdt:P31 wd:Q146.  
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }  
}  
Ongoing...

### 3- Requirements Elicitation :  
Simple non-academic explanation of why we do requirements elicitation : Do not waste of your time and also your stakeholders!  
More academic explanation of what is requirements elicitation : [requirements elicitation is the practice of researching and discovering the requirements of a system from users, customers, and other stakeholders](https://en.wikipedia.org/wiki/Requirements_elicitation).   
The questions about requirements elicitation can be derived from theese 3 questions:  
* What is the scope of project?
* What are the expectations of stakeholders and users ? Is the problem well defined for both sides ? 
* What are the dynamics - statics of the requirements / the volaility of needs. 

### 4- Django :   
* Starting a django project from a command line : django-admin startproject projectname   
* Starting a django app from a command line : django-admin startapp appname   
* URL mappings and settings configurations are made.    
* Templates configurations from project.settings are made .   
* Loading static files and configuring project.settings according to folder are made .   
* Creating models and migrating them .   
* Population scripts (faker)   
* Model-Templates-View Paradigm   
* Django forms basics , form validation and model forms .   
* Relative URLs with Templates and URL Template inheritance .   
* Custom Template Filters ongoing ... 
* Password and user models together with a user login and registration logic are learned.    

### 5-HTML-CSS-JavaScript-Jquery-Bootstrap :   
 
Ongoing...  