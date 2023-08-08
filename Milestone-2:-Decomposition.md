# Task 1: Entity-Relationship Diagram
The original dataset includes the following columns: Competition Title, Competition Date, First name, Last name, Nation, Start Number, Rank, Qualification, Qualification 1, Qualification 2. Semifinal, Final, Category.

Since this data set only pertains to bouldering competitions, the "category" column is irrelevant. 

Results are in qualification, semi-final, and final columns. In some competitions, there are multiple groups for qualifications, and when that is the case the results were split in the data set to indicate which qualification group the climber was in. However, this distinction is of little use to us and the data from the qualification columns will be combined into one column during normalization.

Results in the data set are given in the format T_z_. T corresponds to top, which means the climber reached the top hold and finished the problem. z corresponds to zone, which means the climber reached the zone hold and partially finished the problem. The numbers before each correspond to how many tops or zones were reached, and numbers after signify how many attempts were taken. All of these values will be decomposed into separate attributes. Since results for each round are structured the same way, it is simpler to add the round/level as an attribute (with possible values 'q', 's', 'f') in the results entity.

After looking through the given attributes, here is our initial decomposition as an entity-relationship diagram:

<img src="https://github.com/bbarrs/db_boulder_results/assets/113398948/5b25b546-b4ce-4e15-a1dc-a028c9750bdc" width="400"/>

The .mwb file for the ERD can be found [here](https://github.com/bbarrs/db_boulder_results/blob/main/boulder_results_model.mwb).

# Task 2: Database Build Plan
#### Creation of tables
1. Identify entities and attributes
1. By creating our entity-relationship diagram within MySQL Workbench, we are able to translate our model tables into tables for the database
    1. This included defining tables, identifying primary keys, and creating relationships between tables with foreign keys

#### Pre-import manipulation & transformation
1. Delete “Category” column in Excel
1. Change case of climbers’ last names to proper case using the =PROPER() formula
1. Utilize a [user-defined function](https://www.extendoffice.com/documents/excel/707-excel-replace-accented-characters.html) found online to remove all accents from names
1. Combine data in the qualification columns in Excel
    1. Select the starting cell of the column where we want the combined data to go
    1. Type = and select the first qualification column we want to combine
    1. Type & and select the next qualification column we want to combine 
    1. Type & and select the third qualification column we want to combine 
    1. Drag cursor across the entire range of cells of the two columns we want to combine
    1. Press the enter key to merge these columns
        1. Repeat again so all three qualification columns are merged
        1. Every tuple has only one non-null value for all qualification columns, making this concatenative method possible
1. In Excel, add different columns that individually correspond to tops, zones, top_attempts, and zone_attempts for all rounds (qualification, semi-final, and final)
    1. An example column name could be “zone_final” or “top_attempts_qual”
1. Using Python, we would devise a regex pattern that is able to accurately capture the number of top reaches, zone reaches, top attempts, and zone attempts
    1. Initially, something like ```(\d{1,2})T(\d{1,2})z((?=\d+))(\d+)``` might work, where each capturing group matches these four variables
1. Import Pandas to read and write in the CSV
1. Record by record, match the four variables and write their values to the cells corresponding to their suitable column
1. Further clean the data by removing spaces and nonprinting characters from the text via a combination of TRIM, CLEAN, and SUBSTITUTE functions in Excel

#### Import processes
1. For the sake of a simplistic import process, we will create a new schema that follows the design of the Kaggle dataset after our pre-import manipulation
    1. We will use a robust CREATE TABLE statement to create this main data table
    1. We will import our CSV into MySQL Workbench using Table Data Import Wizard

#### Post-import manipulation & transformation
1. For all attributes, individually use a SELECT statement with the DISTINCT keyword for said attribute to ensure that there are no typos
1. Use ALTER TABLE statements to add new attributes to the master table that pertain to attributes of individual tables
    1. Create columns “comp_name”, “comp_city’”, “comp_country”, etc.
1. Decompose “Competition Title” column
    1. Delete year at end of string
    1. Grab the country code from parentheses using SUBSTRING_INDEX with parentheses as the delimiter
    1. Delete country code
    1. Grab city using SUBSTRING_INDEX(‘ ‘, -1) with space as delimiter and taking the last word adding to comp_city column
    1. Delete city, hyphen, and extra space using SUBSTRING
    1. Save remainder as comp_name
1. Decompose “Competition Date” column
    1. Check if column has hyphen in 3rd or 4th position to see if it occurred over one month
    1. If yes, use hyphen as delimiter followed by space as delimiter to grab the 2 numbers and month to get start and end date using SUBSTRING_INDEX
    1. If no, use hyphen as delimiter followed by space as delimiter to grab the start number and start month from first half and end number and end month from the second half using SUBSTRING_INDEX
1. Create individual tables representing entities and relationships according to the earlier entity-relationship diagram
    1. As aforementioned, this includes defining relationships, identifying primary keys, and creating relationships with foreign keys – all can be done using MySQL Workbench’s GUI
1. Populating tables with data from our master table
    1. Select distinct climber first and last names and countries and insert them into the climbers table
        1. Create a column in the master table for climber_id
        1. Grab climber_ids from climber table for master table using UPDATE…JOIN…SET…WHERE using climber names and countries
    1. Select distinct comp_name, city, country, start date, and end date and insert them into the competition table
        1. Create a column in the master table for comp_id
        1. Grab comp_ids from competition table for master table using UPDATE…JOIN…SET…WHERE using competition name, location, and date
    1. Each row in the master table represents a competition entry Insert these into comp_entry by grabbing the climber_id, comp_id, start number, and rank from each row
    1. The final step is to link results from each row to the results table and the comp_entry table
        1. Create a column in the master table for entry_id
        1. Grab entry_ids from comp_entry table for master table using UPDATE…JOIN…SET…WHERE using climber_id and comp_id
        1. Insert entry_id, parsed rows for qualification, and ‘q’ for level into the results table
        1. Repeat for semifinals (‘s’) and finals (‘f’). Ignore null results.
1. Delete master table.


