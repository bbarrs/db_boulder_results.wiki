# Task 1: Entity-Relationship Diagram
The original dataset includes the following columns: Competition Title, Competition Date, First name, Last name, Nation, Start Number, Rank, Qualification, Qualification 1, Qualification 2. Semifinal, Final, Category.

Since this data set only pertains to bouldering competitions, the "category" column is irrelevant. 

Results are in qualification, semi-final, and final columns. In some competitions, there are multiple groups for qualifications, and when that is the case the results were split in the data set to indicate which qualification group the climber was in. However, this distinction is of little use to us and the data from the qualification columns will be combined into one column during normalization.

Results in the data set are given in the format T_z_. T corresponds to top, which means the climber reached the top hold and finished the problem. z corresponds to zone, which means the climber reached the zone hold and partially finished the problem. The numbers before each correspond to how many tops or zones were reached, and numbers after signify how many attempts were taken. All of these values will be decomposed into separate attributes. Since results for each round are structured the same way, it is simpler to add the round/level as an attribute (with possible values 'q', 's', 'f') in the results entity.

After looking through the given attributes, here is our initial decomposition as an entity-relationship diagram:

<img src="https://github.com/bbarrs/db_boulder_results/assets/113398948/5b25b546-b4ce-4e15-a1dc-a028c9750bdc" width="400"/>

The .mwb file for the ERD can be found [here](https://github.com/bbarrs/db_boulder_results/blob/main/boulder_results_model.mwb).

# Task 2: Database Build Plan

