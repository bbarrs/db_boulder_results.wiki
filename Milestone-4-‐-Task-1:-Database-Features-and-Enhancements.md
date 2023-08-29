# Database Features and Enhancements

## Overview
We enhanced our database by developing a front-end PHP server on AWS to act as a leaderboard for bouldering fans and competitors. This made sense as an enhancement because of the statistical component of competition results, the desire to interact with the database in a user-friendly way, and both of our desires to gain some experience with front-end development. Neither of us had any experience with PHP or HTML, so a large part of this process was learning code structure and finding solutions to the issues that came up. 

This was a multi-step process, and the components of this page are outlined as follows:

* [Database Migration from Localhost to AWS](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#database-migration-from-localhost-to-aws)
* [Apache Web Server Creation in AWS](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#apache-web-server-creation-in-aws)
    * [Apache-MySQL Connection](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#apache-mysql-connection)
    * [PHP-MySQL Connection](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#php-mysql-connection)
* [PHP Front-end Development](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#php-front-end-development)
    * [Search By Competition](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#search-by-competition)
    * [Search By Climber](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#search-by-climber)
    * [Main Results Search](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#main-results-search)
    * [Webpage Header](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#webpage-header)
    * [Query Pages](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#query-pages)
* [Other Troubleshooting](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#other-troubleshooting)
* [Reflections](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#reflections)
* [Video Demo](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#video-demo)


## Database Migration from Localhost to AWS
Our first enhancement was migrating our database from a local computer to Amazon's Relational Database Service (RDS). This was beneficial because we had suffered from some technological failures (dead laptop), so keeping our database in the cloud prevented us from losing our data. It also allowed us to both work with it at once and attach it to a web server. It took a while to figure out how this was done: Sifting through AWS documentation took a while because their documentation is quite thorough, and YouTube tutorials ended up being our solution. We first tried using AWS Database Migration Service by following 
[this tutorial](https://aws.amazon.com/tutorials/move-to-managed/migrate-my-sql-to-amazon-rds/), but it turned out that the AWS Academy Learner Lab does not give access to the DMS service.

We ultimately figured out how to export a database to a `mysqldump` using [this Youtube tutorial](https://www.youtube.com/watch?v=fX4-YiXxTn0). We ran into an issue regarding a version error the mysqldump function, but this was solved using [this StackOverflow post](https://stackoverflow.com/questions/15644697/mysqlworkbench-giving-version-error-on-exporting-database
). We then figured out how to bring this dumpfile into AWS RDS using [this Youtube tutorial](https://www.youtube.com/watch?v=7st8lYP_mJs). We ran into an issue connecting to the AWS database, but we learned it was a result of not updating our security group to allow access, as explained on [this StackOverflow post](https://stackoverflow.com/questions/65210574/mysql-workbench-wont-connect-to-aws-rds-db-error-unable-to-connect-to-local).

Our final AWS RDS used this info for connection:
* Hostname (endpoint): boulder-results.cwytbia1ujp1.us-east-1.rds.amazonaws.com
* Port: 3306
* Username: admin

## Apache Web Server Creation in AWS
Our next step was creating a web server in AWS. Following ClassLab 7-1, we created an EC2 instance running RedHat Linux called `Boulder-Results Server`. By following the beginning of [this tutorial](https://www.youtube.com/watch?v=Ev3--3aX2X0), we were able to find the correct command to ssh into our server. This video was particularly useful as we encountered a minor issue wherein our pem key did not have proper permissions, and access to the server was denied. However, the solution to this issue was covered in the tutorial; by changing the file permissions of the pem file to read-only, we were able to successfully log in to our server and continue following the instructions on ClassLab 7-1. We elevated our user privileges and installed Apache Web Service (aka httpd) with the instructions on Step 4 of ClassLab 7-1.

One thing that was super helpful was creating an Elastic IP address for our instance. Generally, EC2 instances have variable IP addresses assigned by AWS each time they are restarted. This can lead to issues with connecting to them via SSH and especially when writing PHP files that rely on the database IP. AWS has the option to create an Elastic IP address for an instance that doesn't change when it is restarted, which helps circumvent these issues. We created one for our instance using [this tutorial](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html#using-instance-addressing-eips-allocating), giving us the consistent Elastic IP Address: `34.207.1.29`.

### Apache-MySQL Connection
The next step was connecting our server to the database to ensure we could access it from our EC2 instance. This was initially not working, but we did a few things to solve our issue and prove connection. First, we linked our AWS RDS database to our EC2 instance within AWS. Then, when we tried to connect it said `Permission Denied`. After reading [this StackOverflow post](https://stackoverflow.com/questions/41178774/connect-database-error-type-2002-permission-denied), we learned that the Apache server's default settings prevent it from connecting to databases, so we adjusted these and were finally able to connect. We used [this tutorial](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html) to connect to the database. We then followed Step 7 of ClassLab 7-1 to create a connection on MySQL to our hosted database, using our endpoint as the hostname and admin as the username. 

### PHP-MySQL Connection
After proving our database connection with Apache, we wanted to test querying the database using PHP. For this, we tried to implement ClassLab 7-2, although we were fairly unfamiliar with the syntax and were unsuccessful in obtaining results. To allow the PHP to access it through HTTP traffic, we added an inbound rule to the database security group for HTTP (Port 80). We were able to connect to the database using [this tutorial](https://www.geeksforgeeks.org/connect-php-to-mysql/) and then we were eventually able to generate some results using [this tutorial](https://www.w3schools.com/php/func_mysqli_query.asp). 

## PHP Front-end Development
Following our successful PHP-MySQL connection, it was time to begin the development of our front-end leaderboard. First, we decided to configure VS Code for remote development using SSH so we did not have to use a command-line editor. We installed an extension from Microsoft called "Remote - SSH" (Extension ID: ms-vscode-remote.remote-ssh) that allowed us to open any folder on a remote machine using SSH. We opened our SSH configuration file and entered the appropriate hostname (34.207.1.29), user (ec2-user), and identity file (~/Downloads/"boulder key pair.pem"). We briefly encountered an error that stated we did not have appropriate permissions to access /var/www/html on the remote server. However, this [StackOverflow post](https://stackoverflow.com/questions/66496890/vs-code-nopermissions-filesystemerror-error-eacces-permission-denied) explained that we simply had to transfer ownership of this file to our user. As such, we were able to access the necessary folders on VS Code.

We then decided to familiarize ourselves with HTML and the process of making a leaderboard with PHP by following the instructions on [this site](https://www.geeksforgeeks.org/how-to-make-a-leaderboard-using-php/#). We already had a running database and were familiar with the process of connecting to it with MySQLi, so the main takeaways were the usage of table, body, and HTML tags to garner output in a table format. We then found [a tutorial](https://www.youtube.com/watch?v=hnIOD-IsGZg) that explained how to develop a site with filters, date ranges, search capacity, and multiple pages. This tutorial acted as the basis of our site, as it adequately provided details on how to use HTML to create search bars, dropdowns, tables, and a header. We used the code from this tutorial to style our site and create a header. Now, it was time to properly integrate results from our database.

### Search By Competition
Using the tutorial's basic framework, we created the "Search By Competition" page first. We wanted users to be able to see competition info just by searching for part of or full competition's name. We chose to display the amount of competitions (33), the full Competition Name, City, Country, Start Date, End Date, # of Entrants, and Successful Top Rate. While the first 5 columns were already stored in the database, the last two were calculated. # of Entrants was calculated by aggregating the number of times each competition showed up in the `comp_entry` table, and Successful Top Rate was calculated by dividing the total # of tops by the total # of top attempts for each competition.

The main tasks in creating this page were: determining how to link to other pages with buttons, determining how to transmit information using GET and POST, remapping the entry fields and table columns from the demo to our desired elements, designing the query, researching different search mechanisms for fuzzy querying, and incorporating prepared statements. 

We wanted to make the search tool as accessible as possible, so we didn't want to use exact searching. We did some research into the Levenshtein algorithm and other natural language processing, but they seemed beyond the scope of this project. [This site](https://code-boxx.com/mysql-search-exact-like-fuzzy/#google_vignette) had some different options for fuzzy querying, and we ended up using the `LIKE` operator, which finds results that contain the user input in some way. By sandwiching input between percent signs (`%input%`), the LIKE operator will search for results that contain the input with any combination of characters on either side.

In order to prevent SQL injection, we decided it was important to use prepared statements in our queries. Combining this with our fuzzy querying led to some issues, because we wanted to append percent signs on either side of the input. However, MySQL didn't accept preparing a statement like `%?%`, so we appended the % signs when grabbing input from POST, allowing us to format the query like `WHERE comp_name LIKE ?`.

This file can be found [here](https://github.com/bbarrs/db_boulder_results/blob/main/frontend/search_by_comp.php). Here is what the page looks like:  
<img width="1440" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/acd9a501-29fa-4c73-8b1f-020f86f8ed00"> 

### Search By Climber
After implementing the Search By Competition page, we transferred our code and knowledge toward developing the Search By Climber page. This page allows users to search for climber stats by first and last name and returns the number of climbers (1830), their Nationality, # of Competitions, # of Wins, Win Percentage, and Average Rank. # of Competitions was calculated by counting how many times the climber_id appeared in the `comp_entry` table, # of Wins was calculated by counting how many entries with their climber_id had rank 1, Win Percentage was calculated by dividing # of Wins by # of Competitions, and Average Rank was calculated by averaging the rank for each climber in the `comp_entry` table.

This page follows almost the exact same flow as Search By Competition, so the main tasks in creating this page were: adding an extra search field, modifying the table titles and display fields, and changing the links for POSTs and buttons. 

This file can be found [here](https://github.com/bbarrs/db_boulder_results/blob/main/frontend/search_by_climber.php). Here is what the page looks like:  
<img width="1440" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/4892c276-8478-4253-a65b-4b4c2a732918">   

### Main Results Search
With new experience from creating Search By Competition and Search By Climber, we set out to create the Main Results Search page. The Main Results Search page is designed to give as much search capability to users as possible for them to see competition results. We set up 7 search fields: Competition Name, Competition Country, Start Date, End Date, Climber First Name, Climber Last Name, and Climber Nationality, and then we set up 11 table return fields: Competition Name, Competition Country, Dates (Start and End), Climber Name (First and Last), Climber Nationality, Start Number, Rank, Qualifiers Results, Semifinals Results, and Finals Results. The site allows you to fill all fields, some fields, or no fields, handling this variance using a compound search procedure. All results are displayed as `a/b T c/d Z` standing for _a_ Successful Tops, _b_ Top Attempts, _c_ Successful Zones, and _d_ Zone Attempts. 

The main tasks in creating this page were: modifying the search fields, modifying the table titles and display fields, changing the links for POSTs and buttons, designing a flexible compound query, enabling the compound search, and incorporating prepared statements.

Compound searching proved to be fairly difficult to implement, and adding this feature with prepared statements made it even harder. Researching compound searching on ChatGPT, I was able to construct a system that allowed for a variable amount of search fields. In order to achieve the desired results, each grab from POST added the POST value to an array called `$bindParams[]` and added a SQL clause to an array called `$conditions[]`. `$bindParams[]` held the actual data, and `$conditions[]` held strings to make the SQL query work as a prepared statement, such as `"co.comp_name LIKE ?"`. Finally, an 's' was appended to a string called `$types` to be used for `$stmt->bind_param`. The base `$query` is then concatenated with each of the statements in `$conditions[]` using `implode()` to make sure the `AND`s lined up. Then the statement as prepared using, and parameters were bound using `$stmt->bind_param($types, ...$bindParams);`, which expanded the array to reach all the prepared values. With this, the rest of the search & result process operated similarly to the other search pages.

This file can be found [here](https://github.com/bbarrs/db_boulder_results/blob/main/frontend/search_for_results.php). Here is what the page looks like:  
<img width="1440" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/94c2bcd4-e665-41f6-bf25-0bba7e3e0b32">  

### Webpage Header
We used a header php file to create a consistent header throughout the site. This header was very similar to the header used in the front-end tutorial we used (see above), but we modified it to meet our desired pages/links. We made the home page `search_for_results.php` and designed a drop-down menu that lists **Main Results Search** (homepage), **Search by Competition** (`search_by_comp.php`), **Search by Climber** (`search_by_climber.php`), and **Queries**, which led to a side-drop-down, containing **Home-Field Advantage** (`query1.php`), **Start Number Success** (`query2.php`), **Winningest Climbers** (`query3.php`), and **Competition Difficulty** (`query4.php`).

The webpage header file can be found [here](https://github.com/bbarrs/db_boulder_results/blob/main/frontend/z_header.php). Here is what the header looks like:  
<img width="1410" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/f4caa6b0-ce22-4d10-bb33-7915665daa27"> 

### Query Pages
The query pages were constructed after the three main search pages to demonstrate the implementation and proper functionality of our database. They also provided some interesting and insightful statistics relative to sport bouldering. These pages were easily developed using a similar framework to that of the search pages. However, since there is no user input for these queries, the one main difference was that there was no need to utilize prepared statements. We instead simply utilized `$conn->query($query)`. Otherwise, the code is almost identical to the search pages.

A robust discussion of our queries and our reflections on the process of building a database with a goal of learning from the data can be found [here](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-2:-Answering-Questions).

## Other Troubleshooting
The main issue that we continually faced was our EC2 instance crashing. At seemingly random times the instance would stop working, the website wouldn't load, and the ssh would terminate. We deduced that this would only occur when both of us were connected at once, which likely led to CPU overload. We also realized that we hadn't closed our MySQLi connections in any of our PHP pages, so we implemented that functionality at the end.

## Reflections
We ended up very satisfied with the work we put into this project. We spent more time than we had initially expected to complete the front-end, but this led to a better end result and lots of learning. Since neither of us had ever used AWS (mostly), HTML, CSS, or PHP before, it took quite a while to get our code in working condition, but now we feel much more capable with these languages. Formatting was something neither of us had really considered in the past since we've mostly worked on back-end development, so the need to make design choices was also a fun new challenge. Additionally, we got more experience making very complex queries, which was difficult but exciting once we saw viable results. If we were to continue this project, we might analyze our query results further to determine actual correlations using data analytics (which neither of us have experience with). Overall, this was a fun and useful project to work on, and we're glad we found a data set that matched our shared interest in bouldering.

## Video Demo
A demo of our front-end site can be found [here](https://drive.google.com/file/d/1iUgmPYl4vrUI2w6L4MXh0tzHmC2raPtR/view?usp=sharing).