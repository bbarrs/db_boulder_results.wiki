# Task 1: Database Creation
## Import Script
All commands in the import script should be run as is in order upon successful data import. The full script can be found [here](https://github.com/bbarrs/db_boulder_results/blob/main/boulder_results%20creation.sql), and the script flow is as follows:
1. Create all tables (climber, competition, comp_entry, results)
1. Remove entries without a start number (one competition did not provide start number info)
1. Populate climber table
1. Decompose Competition Title into name, city, and country
    1. Competition Titles were of the form "_name_ - _city_ (_country_) _year_" (eg. "European Youth Championships (B) - Brixen (ITA) 2019"). We used SUBSTRING and SUBSTRING_INDEX to parse the different elements from the string and get rid of extraneous hyphens, spaces, and parentheses.
1. Decompose Competition Date into start date and end date
    1. Competition Dates were of the form "_start number_ - _end number_ _month_ _year_" (eg. 2 - 9 September), with one competition spanning 2 months and having the form "31 August - 2 September 2018". End dates were easier to parse, as they consisted of the words after the hyphen. Start dates involved finding the first word and last two words using SUBSTRING_INDEX. We checked the hyphen position to determine if it was the special case of a competition spanning two months, and for this we found the first two words and last word (the year) to get the start date.
1. Populate competition table
1. Populate comp_entry table
1. Populate results table (adding qualifications, semifinals, and finals)

**Populated Tables:**

<img width="239" alt="cs 61 climber table" src="https://github.com/bbarrs/db_boulder_results/assets/113398948/0ac53957-398d-4317-8c7e-47a8a59c1e32"> <img width="409" alt="cs 61 competition table" src="https://github.com/bbarrs/db_boulder_results/assets/113398948/5163974f-b00d-4fa7-bae7-48478fee3470"> <img width="254" alt="cs 61 comp_entry table" src="https://github.com/bbarrs/db_boulder_results/assets/113398948/f703ec88-4858-4340-85ad-76329dcfe147"> <img width="265" alt="cs 61 results table" src="https://github.com/bbarrs/db_boulder_results/assets/113398948/205c50b2-717c-4a4f-9454-19f3cf62baf9">


**Reverse-Engineered E-R Diagram:**

<img width="350" alt="cs 61 reverse erd" src="https://github.com/bbarrs/db_boulder_results/assets/113398948/3aabdc93-b2e0-4aca-bda7-9ae9bbffbe91">


# Task 2: Data Importation
## Pre-Importation Manipulation & Transformation
Prior to the importation of our data, there were a number of changes that we made to best prepare and clean up our data.

### Removing Diacritics
First, we decided that we wanted to remove diacritics in our normalization process for the sake of simplistic information retrieval and compatibility across different applications such as Microsoft Excel and MySQL Workbench. For example, the first and last names of many climbers contain accented characters that could potentially pose an issue if different encoding systems are dealt with.

To remove diacritics, we first opened our .csv -- since we are using MacOS, our .csv opened in Numbers. We then highlighted the column "LAST", corresponding to the last name of each climber, by clicking on the first last name and then entering CTRL+Shift+Down Arrow:  
<img width="151" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/397f22ad-ae98-4e60-b275-c03a2f45fda2"> 

We then copied these values with CTRL+C and pasted them into a [website that removes diacritics](https://codebeautify.org/remove-accents).  
<img width="703" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/98ab1bd5-8b27-40d9-a683-fd29fed793fb"> 

From here, we clicked the "Remove Accents" button and copy the new text to our clipboard. We then pasted this data into the still-highlighted row in our .csv.  
  
<img width="147" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/3b5d13b8-790f-470d-b270-7ec1506e70a2">    

As you can see, there are no accents. The same process applies to the "FIRST" column, corresponding to the first name of each climber. 


### Deleting the "Category" Column
Since our data set only pertains to bouldering competitions, the "Category" column is irrelevant. As such, we decided to eliminate this column before importing.

First, we opened our .csv in Excel and highlighted the entire "Category" column by clicking on the first cell and then entering CTRL+Shift+Down Arrow.   

<img width="69" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/f726af03-bce7-4841-8eb2-59a218f64a23"> 

We then simply deleted this column with the Delete button.  
 
<img width="198" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/0d7bc790-0c81-4e18-afda-52078428d038">    
 

### Converting the First and Last Name to Proper Case
While skimming through the data, we noticed that many of the climbers' names were written in uppercase, lowercase, or a combination of both. For data consistency, readability, and standardization, we decided to convert the names of all climbers into proper case.

First, we decided to convert last names to proper case. We right-clicked on the column that we wanted to convert into proper case and clicked the "insert" button to make a new temporary column.  
<img width="314" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/5e0add1b-b99d-4020-8ae3-f4f8a9746362">. 

In the first row of competition entries (ignoring the first as they are just headers), we clicked on the cell in the temporary column. We then went to Formulas > Text > PROPER Formula:   
<img width="279" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/e2d240d2-613e-42e0-b77d-47a7863514b4">. 

Now, in the column corresponding to the climbers' last names, we highlighted the entire column with CTRL+Shift+Down Arrow, giving us the following formula:  

<img width="172" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/b34dcfcf-aaa6-4052-bb23-fad93ee4017e">. 

We then clicked the green checkmark to enact the formula, successfully converting all last names to proper case in the temporary column. We then copied these values with CTRL+Shift+Down Arrow and CTRL+C, and subsequently pasted them into the original "LAST" column. We then deleted the temporary column.

The same exact steps were followed for the "FIRST" column, thus allowing us to convert both the first and last name to proper case.

### Removing spaces and non-printing characters
We wanted to further clean the data by removing spaces and non-printing characters from the text. This was done through a combination of Excel's TRIM and CLEAN functions. We followed a very similar process to that required for converting the first and last name to proper case.

First, we inserted a new column. This column would temporarily hold the trimmed and cleaned data of each column. We then clicked on the cell in the temporary column that corresponded to the first instance of data. In the formula bar, we typed "=TRIM(CLEAN(", and then highlighted the  column we wanted to trim and clean with CTRL+Shift+Down Arrow. We then closed the parentheses and clicked the green checkmark to enact the changes. We then copied the cleaned and trimmed data from the new column and pasted the values in the original column. This process was followed for every column. Here's an example:  
![image](https://github.com/bbarrs/db_boulder_results/assets/64297233/460fc331-c21a-4073-82fa-2e22871082e9)

### Java Decomposition: Competition Results
We created a Java program to decompose the competition results. To do this, the results columns (Qualification,Qualification 1, Qualification 2, Semifinal, Final) were copied into a new spreadsheet. Data from the three qualification columns was combined into one column using the CONCAT function in Excel. This spreadsheet, called `results_simple.csv`, can be found [here](https://github.com/bbarrs/db_boulder_results/blob/main/csv_versions/results_simple.csv). The Java program read this CSV and wrote another CSV called `results_simple_decomp.csv` with columns Qtops, Qzones, Qt_atts, Qz_atts, Stops, Szones, St_atts, Sz_atts, Ftops, Fzones, Ft_atts, Fz_atts that can be found [here](https://github.com/bbarrs/db_boulder_results/blob/main/csv_versions/results_simple_decomp.csv).

As explained in Milestone 2, the Kaggle Dataset formats competition results as "_T_z__". The number before T corresponds to successful tops, the number between T and z corresponds to successful zones, and the numbers following z correspond to top attempts and zone attempts. For example, _"2T4z58"_ corresponds to 2 tops, 4 zones, 5 top attempts, and 8 zone attempts. This would be simple enough to decompose, except the lack of delineation between top attempts and zone attempts required a more thorough and involved decomposition.

To understand the issue, look at the following results: _"2T4z58"_, _"4T8z814"_, _"6T8z109"_, _"3T6z1210"_. As shown, the attempts substring (digits after 'z') can range from 2-4 digits.

If it's 2 digits, the first digit represents top attempts, and the second digit represents zone attempts.
* _"2T4z58"_ has 5 top attempts and 8 zone attempts

If it's 4 digits, the first two digits represent top attempts, and the second two digits represent zone attempts.
* _"3T6z1210"_ has 12 top attempts and 10 zone attempts

If it's 3 digits, more logic is involved, as the string can be split two ways.
* _"4T8z814"_ has 8 top attempts and 14 zone attempts (Decomposition 1-2)
* _"6T8z109"_ has 10 top attempts and 9 zone attempts (Decomposition 2-1)

To handle 3 digits, the Java program checks if taking the first digit as top attempts and second two as zone attempts (Decomposition 1-2) makes sense since there must be more or equal attempts to completions. If not, it takes the first two digits as top attempts and the third as zone attempts. 

## Import Method & Processes
### Table Data Import Wizard
Before running our SQL script (see above), we created a database called `boulder_results` using `CREATE DATABASE boulder_results; USE boulder_results;`. We then used the Table Data Import Wizard to import our [cleaned data](https://github.com/bbarrs/db_boulder_results/blob/main/csv_versions/boulder_results_preimport_combined.csv) into MySQL Workbench. _Please be aware this was performed on a Windows device, and the Table Data Import Wizard can have different settings with different OS's and versions of MySQL Workbench._ For the script to work, we named our table `results_csv` and **set the StartNr field type to import as "text"** (all other fields can be left as is either text or int). This is important because the database contains some competitions that do not record Start Numbers, and for the sake of simplicity, we decided to remove them from our dataset after import. Upon successful import, the Table Data Import Wizard should read _9741 records imported_, and we are ready to run our import script. 

<img width="350" alt="cs61 table data import results_csv" src="https://github.com/bbarrs/db_boulder_results/assets/113398948/162df574-d5fb-4a0e-8b2d-2f47addb6ee7"> <img width="350" alt="cs 61 table data import field types" src="https://github.com/bbarrs/db_boulder_results/assets/113398948/3b472fee-ae50-4aa3-8a0e-e4ba3d9b336e"> <img width="350" alt="cs 61 table data import completed" src="https://github.com/bbarrs/db_boulder_results/assets/113398948/2f444071-09ab-4baf-80b6-6d9a32affd23">

## Addressing Possible Issues
During our process of cleaning up the data set and importation of the data, there were a number of data changes that we had to make to address certain issues.

### Shortcomings of Online Diacritic Remover
While the website that removes diacritics was largely successful in syntactically deaccenting the first and last names of the climbers, there were occasional characters that were not recognized by the online tool but still posed issues for the data set's compatibility with MySQL Workbench. Namely, the original csv on Kaggle has the names of two different climbers with the characters • and °, respectively:  
<img width="1061" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/042f4d6d-3665-4b15-8dc7-5cd728979379">  
<img width="1061" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/451c719a-2362-48f3-be07-dc45054b3226">  

As such, we used Excel's Find and Replace All functionality to manually remove these characters.


### Duplicate Competition Entries
Upon further examination of the data set once imported to MySQL Workbench, we found that each unique competition entry in the master table was actually duplicated. This can be seen in the original Kaggle data set as well:
<img width="1046" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/8a057f3f-337e-4e5e-a201-6851c6331a7e">  
For example, the climber Lola Sautier competed in two competitions, yet each competition has two separate records. 

Still, this problem was easily resolved. When populating the tables decomposed from the master table, we simply made sure that each INSERT statement included a DISTINCT clause -- this way, no single record was inputted into the decomposed tables more than once. For example:   
<img width="661" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/ce79be80-b2b1-4dd8-a8a9-f08c46170bce">  

### Null StartNr Values
For one competition, there were null values for StartNr. This competition was "European Youth Cup (B) - Soure (POR) 2019". The records for this competition can be found on the Kaggle data set:    
<img width="1056" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/5b8e3226-51b2-4a7a-841e-c197861d88c3">

We decided that this competition should be rendered as invalid as did not include all of the desired data. We would not be able to include this competition in any queries that consider the position in which a climber goes out, so we decided to get rid of this competition by deleting all records with a null StartNr in MySQL Workbench.   
 
<img width="420" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/04efaa6c-2ca9-4fbf-970a-156da4f31b55">

# Task 3: Execution of Example SQL Query
When we first identified this dataset, we developed a number of initial questions that we could use our database to answer. To demonstrate the successful implementation of our database, our initial query finds the "winningest" climbers.

## Query
 Since there is no one definition of "winningest", we decided to look at three metrics:
1. **Number of Wins:** This is the raw number of wins in competition, measuring who has "won" the most times.
1. **Win Percentage:** This is the raw number of wins divided by the number of competition entries for each climber, measuring who has won most often.
1. **Average Rank:** This is the average final rank in competitions for each climber, measuring who has done the overall best across all competitions.

Our query calculates these values for each climber and displays them next to their names. To display number of wins and win percentage alongside average rank, we used a left join with a subquery to count how many times climbers were ranked 1 (won the competition).

<img width="515" alt="cs 61 query" src="https://github.com/bbarrs/db_boulder_results/assets/113398948/25555bfe-2982-4f5f-9023-2460c7121a43">

## Results
<img width="295" alt="cs 61 query results" src="https://github.com/bbarrs/db_boulder_results/assets/113398948/a2afb4dd-9c5e-4650-be7b-3a8b3b68e116">

By using MySQL Workbench's GUI or ORDER BY statements, one is able to sort the results of the query to examine who has done the best in each metric. These are: 
* **Number of Wins:** Janja Garnbret (10)
* **Win Percentage:** 3-way tie between Oriane Bertone, Sohta Amagosa, and Ao Yurikusa (each won the competitions they were in, giving them 100%)
* **Average Rank:** also a 3-way tie between Oriane Bertone, Sohta Amagosa, and Ao Yurikusa (1).

This demonstrates a flaw in metrics that don't account for small sample sizes. Oriane Bertone, Sohta Amagosa, and Ao Yurikusa competed in 3, 1, and 1 competitions respectively, so their stats can be misleading. Regardless, this query demonstrates the implementation of our database and the start of our data analysis. More to come in Milestone 4!