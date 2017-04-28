# Refactoring Peteris Krumin's redditriver

## How it works
     * python run.py [port] - runs the web.py app at port 8080 if port is not provided.
     * python bin/update_stories.py collects stories from https://www.reddit.com and update the stories table.
     * python bin/update_stories.py collects subreddits from https://www.reddit.com/reddits and update the 
     subreddits table.

## This directory contains:
------------------------
###./ * requirements.txt
      * run.py

###./bin 
      - python modules and executables for retrieving reddit stories,
      subreddits, finding mobile versions of web pages, and updating
      the retrieved data in the database

      *     autodiscovery.py - discovers mobile versions of web pages
      *     redditstories.py - retrieves reddit stories on front page or
                               any given subreddit
      *     subreddits.py - retrieves the most popular subreddits
      *     update_stories.py - updates stories in the database
      *     update_subreddits.py - updates subreddits in the database

###./config 
      - configuration files of redditriver.com website, tools and
      autodiscovery.py program

      *     autodisc.conf - configuration file of bin/autodiscovery.py program
      *     riverconfig.py - configuration module for bin/update_stories.py,
            bin/update_subreddits.py, bin/autodiscovery.py, and 
            web/redditriver.py

###./db 
      - example sqlite database with subreddits and around 50 stories for each subreddit, 
      and database schema file.

      *     redditriver.db - sqlite3 database with 1351 records in stories table and
            26 records in subreddits table
      *     db.schema.txt - database sql shema

###./html.examples 
      - contains html page fragments of stories, scores, subreddits and next 
      pages of reddit.com. these were used for programming data extractors
      bin/update_stories.py and bin/update_subreddits.py
              
      *     score.html - html code of https://www.reddit.com/info/reddit_id/details
      *     story.html - html code of a single story on reddit front page or any subreddit.
      *     story.new.html - new html code of reddit front page or any subreddit.
      *     story.new.single.html - new html code of a single story on reddit front page or any subreddit.
      *     subreddit.entry.html - html code of a subreddit entry at https://www.reddit.com/reddits
      *     subreddit.entry.new.html - new html code of a subreddit entry at https://www.reddit.com/reddits
      *     subreddit.entry.new.single.html - new html code of a single subreddit entry at https://www.reddit.com/reddits
      *     subreddit.next.page.html - html code of next page <a> link

###./locks 
      - directory containing lock files, used by bin/update_stories.py and
        bin/update_subreddits.py

###./app 
      - the redditriver.com python website/application!!!
      *     redditriver.py - application using web.py to serve the contents of the
                       website
      * stories.py - data model using web.py to handle the CRUD for the app.

      *./static - static content of the website, such as favicon.ico,
               website logo, my photo with reddit t-shirt and css stylesheet.

      *./templates - templates used by redditriver.py. these get rendered by cheetah's
            template engine!
-----------------------------------------------------------------------------

Subrata Sarker, 2017
