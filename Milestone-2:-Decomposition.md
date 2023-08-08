# Task 1: Entity-Relationship Diagram
The original dataset includes the following columns: Competition Title, Competition Date, First name, Last name, Nation, Start Number, Rank, Qualification, Qualification 1, Qualification 2. Semifinal, Final, Category.

Since this data set only pertains to bouldering competitions, the "category" column is irrelevant. 

Results are in qualification, semi-final, and final columns. In some competitions, there are multiple groups for qualifications, and when that is the case the results were split in the data set to indicate which qualification group the climber was in. However, this distinction is of little use to us and the qualification columns will be concatenated during normalization.

Results in the data set are given in the format T_z_. T corresponds to top, which means the climber reached the top hold and finished the problem. z corresponds to zone, which means the climber reached the zone hold and partially finished the problem. The numbers before each correspond to how many tops or zones were reached, and numbers after signify how many attempts were taken. All of these values will be decomposed into separate attributes.

After looking through the given attributes, here is our initial decomposition as an entity-relationship diagram:

![image](https://github.com/bbarrs/db_boulder_results/assets/113398948/5b25b546-b4ce-4e15-a1dc-a028c9750bdc =100x20)

<img src="https://github.com/bbarrs/db_boulder_results/assets/113398948/5b25b546-b4ce-4e15-a1dc-a028c9750bdc" width="200"/>

# Task 2: Database Build Plan
x