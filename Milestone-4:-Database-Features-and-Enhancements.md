# Task 1: Database Features and Enhancements

## Overview
We enhanced our database by developing a front-end PHP server on AWS to act as a leaderboard for bouldering fans and competitors. This made sense as an enhancement because of the statistical component of competition results, the desire to interact with the database in a user-friendly way, and both of our desires to gain some experience with front-end development. Neither of us had any experience with PHP or HTML, so a large part of this process was learning code structure and finding solutions to the issues that came up. 

This was a multi-step process, and the components of this page are outlined as follows:

* Database Migration from Localhost to AWS
* Apache Web Server Creation in AWS
    * Apache-MySQL Connection
    * PHP-MySQL Connection
* PHP Front-end Development
    * Search By Competition
    * Search By Climber
    * Main Results Search
    * Webpage Header
* Main Troubleshooting
* Reflections


## Database Migration from Localhost to AWS
Our first enhancement was migrating our database from a local computer to Amazon's Relational Database Service (RDS). This was beneficial because we had suffered from some technological failures (dead laptop), so keeping our database in the cloud prevented us from losing our data. It also allowed us to both work with it at once and attach it to a web server. It took a while to figure out how this was done: Sifting through AWS documentation took a while because their documentation is quite thorough, and YouTube tutorials ended up being our solution. We first tried using AWS Database Migration Service by following 
[this tutorial](https://aws.amazon.com/tutorials/move-to-managed/migrate-my-sql-to-amazon-rds/), but it turned out that the AWS Academy Learner Lab does not give access to the DMS service.

We ultimately figured out how to export a database to a `mysqldump` using [this Youtube tutorial](https://www.youtube.com/watch?v=fX4-YiXxTn0). We ran into an issue regarding a version error the mysqldump function, but this was solved using [this StackOverflow post](https://stackoverflow.com/questions/15644697/mysqlworkbench-giving-version-error-on-exporting-database
). We then figured out how to bring this dumpfile into AWS RDS using [this Youtube tutorial](https://www.youtube.com/watch?v=7st8lYP_mJs). We ran into an issue connecting to the AWS database, but we learned it was a result of not updating our security group to allow access, as explained on (this StackOverflow post)[https://stackoverflow.com/questions/65210574/mysql-workbench-wont-connect-to-aws-rds-db-error-unable-to-connect-to-local].

Our final AWS RDS used this info for connection:
* Hostname (endpoint): boulder-results.cwytbia1ujp1.us-east-1.rds.amazonaws.com
* Port: 3306
* Username: admin

## Apache Web Server Creation in AWS
Our next step was creating a web server in AWS. Following ClassLab 7-1, we created an EC2 instance running RedHat Linux called `Boulder-Results Server`. We installed Apache BEN

One thing that was super helpful was creating an Elastic IP address for our instance. Generally, EC2 instances have variable IP addresses assigned by AWS each time they are restarted. This can lead to issues with connecting to them via SSH and especially when writing PHP files that rely on the database IP. AWS has the option to create an Elastic IP address for an instance that doesn't change when it is restarted, which helps circumvent these issues. We created one for our instance using (this tutorial)[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html#using-instance-addressing-eips-allocating
], giving us the consistent Elastic IP Address: `34.207.1.29`.

### Apache-MySQL Connection
The next step was connecting our server to the database to ensure we could access it from our EC2 instance. This was initially not working, but we did a few things to solve our issue and prove connection. First, we linked our AWS RDS database to our EC2 instance within AWS. Then, when we tried to connect it said `Permission Denied`. After reading (this StackOverflow post)[https://stackoverflow.com/questions/41178774/connect-database-error-type-2002-permission-denied], we learned that the Apache server's default settings prevent it from connecting to databases, so we adjusted these and were finally able to connect. We used (this tutorial)[https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html] to connect to the database.

### PHP-MySQL Connection
After proving database connection with Apache, we wanted to test querying the database using PHP. For this, we tried to implement ClassLab 7-2, although we were fairly unfamiliar with the syntax and were unsuccessful in getting results. To allow the PHP to access it through HTTP traffic, we added an inbound rule to the database security group for HTTP (Port 80). We were able to connect to the database using (this tutorial)[https://www.geeksforgeeks.org/connect-php-to-mysql/] and then we were eventually able to generate some results using (this tutorial)[https://www.w3schools.com/php/func_mysqli_query.asp]. 

## PHP Front-end Development
BEN

### Search By Competition
Using the tutorial's basic framework, we created the "Search By Competition" page first. We wanted users to be able to see competition info just by searching for part of or full competition's name. We chose to display the amount of competitions (33), the full Competition Name, City, Country, Start Date, End Date, # of Entrants, and Successful Top Rate. While the first 5 columns were already stored in the database, the last two were calculated. # of Entrants was calculated by aggregating the number of times each competition showed up in the `comp_entry` table, and Successful Top Rate was calculated by dividing the total # of tops by the total # of top attempts for each competition.

The main tasks in creating this page were: determining how to link to other pages with buttons, determining how to transmit information using GET and POST, remapping the entry fields and table to our desired elements, designing the query, incorporating prepared statements, and researching different search mechanisms for fuzzy querying. 

This page can be found here.

### Search By Climber
### Main Results Search


Exploration of fuzzy queries: Levenshtein, Natural Language Processing,https://code-boxx.com/mysql-search-exact-like-fuzzy/#google_vignette
