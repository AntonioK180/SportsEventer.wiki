# Why Flask?

 => When we decided, that we are going to build a fully functional website, we had to choose the technologies, that we are going to use. For the Backend our weapon of choice was Flask. Both me and Daniel had previous experience working with Python and Flask and we thought that we would be able to reuse some code from other projects that we have been working on (Completely wrong!).
 
 => Developing the models for our objects (User, Event) was very easy in Python. The fact that virtually everything is public and you don't have to deal with getters and setters really makes everything much easier. Creating and managing all our REST endpoints also was not very complicated. Although Flask provides a tool for automatically making a model RESTFul, I like to have a bit more control on what is happening and also make things more flexible. We manually coded how the Event's and User's data is manipulated and then used a simple JSONEncoder to format the data.

# Why jQuery?
   
 => In the middle of "Milestone I" we decided that our site is not complicated enough and so we added another "Feature" (BIG mistake) and it was a REST API.  
 => After a research we realized, that a RESTFul API cannot be truly implemented into a website, without using JavaScript. Since we had a lot of written code, we didn't want to remake everything and make for example an Angular app. React JS also was an option, but, in my opinion, it required too much additional packages to be installed and it didn't work very well with Flask.  
 => Following the same logic as before, we decided to stick with the lower level solution, which would give us more flexibility. It took me a few hours to get used to the jQuery syntax, but it was fun! The most important thing that we needed jQuery for was AJAX. And this is why I am so thankful, that we didn't chose React or Vue JS. Since jQuery is written in a pretty low level, you have to manually write your AJAX calls and decide which parameters are needed and what should their values be. This is very valuable, in my opinion, because I learnt a lot of things not only about AJAX, but also about HTTPS requests, REST APIs, Website Architecture and others.  
 => After getting to know jQuery and AJAX calls, I think it will be much easier for me to understand how more complex JS tools work!  

# Why Bootstrap?
 => This is a simpler question. Making UI with pure CSS is IMPOSSIBLE. We needed a simple tool, and just used what our classmates recommended us - Bootsrtap Studio.  

# Why MySQL?
 => At first we wanted to use SQLite, but this wouldn't have been enough for the models that we wanted to use. Our next choice was MySQL, because this is what we have the most experience with, since we learn it at school. This turned out to have its pros and cons. The main problem being that our python connector is a bit old and there are some issues with queries being executed at the same time. This problem doesn't have a simple solution and in the future we might have to switch to a more modern way of connecting to the DB.