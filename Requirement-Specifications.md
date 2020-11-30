# Requirement Specification

### Project Description : 

Our project will be a web based project . Users will be authenticated , then they will search for an entity . The query will be searched in Reddit's subreddits , through the usage of Reddit API . Most frequent words that are used with this entity will be shown with a graph / chart .The application will give a sentiment analysis based on reaction obtained from posts . Users will have a search history to compare the trends , or just to take a look what they have searched before. The intended audience will be the ones who wants to search Reddit's certain subreddit ,it's relation with other contents/words and analyze people's reaction.  

### Functional Requirements : 

* User will login with e-mail and password.
* Topic selected by user will be searched within Reddit through API. The date interval for the search will be configured by user . 
* Relevant words/entities according to search will be ranked and shown with a graph and/or chart. 
* Graphs/charts can be downloaded in a certain format .  
* The sentiments in posts will be acquired and shown with a graph and/or chart. 
* Analysis of data may take longer time than the user's presence in the website , thus , an e-mail will be send to notify the user about results. 
* Users will have a history of search . They will have a chance to compare previous search's results with today's.  

### Nonfunctional Requirements : 

* The application will be able to run in the most frequently used internet browsers(Opera , Chrome , Mozilla , Explorer, Safari etc).
* The application will be hosted on AWS . 
* The application will be able to send e-mails to user to inform about the search's condition .   
* User's information will be encrypted in database. 
* Search history will be kept for each user seperatly.
* Trend analysis will be kept for each user separatly. 
* Application should serve X users at the same time . (X is a number , that will be determined later)
* No profiling options , since it's forbidden in terms of usage of Reddit API.   




