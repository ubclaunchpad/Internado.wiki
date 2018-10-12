# Database Options

There are many possible database technologies and combinations thereof we could use for our project. This is a wiki page to flesh out thinking on the options available to us for our database. Especially because of our limited time frame, we should make our database design choice carefully because we likely won't have time to migrate data and make the required changes to our code later if we run into a road block issue.

## Requirements

It is of paramount importance for us to think about what characteristics our database should have based on the requirements for our application. This should ideally also include what future requirements we may need to handle. Here are some of our requirements for the foreseeable future that the database will have an impact on (please add more if I have missed any): 

* Data store for internships, users, and related data
* Fast search through lots of internship related text (e.g. titles, descriptions)
* Search that can rank results based on relevance, location, and other properties
* Search that doesn't require exact matches for keywords using techniques such as stemming and fuzzy search

Since any database has the capability of just storing our data, the main technical issues for our project are related to search which is a core functionality. If users can't search the data and just have to look through a list of internships, the app will be of little use. 

## Other considerations

Beyond technical requirements, there are other things we should take into account before choosing a database. Below are some of the variables that we should examine before locking ourselves in to a database:

* Our level of experience with the technology
* Completeness and quality of documentation
* Monetary cost (Bruno has informed me there will be an announcement soon regarding what costs will be covered)
* Compatibility with other technologies

## Solutions

### Postgres SQL

Postgres SQL is a good option