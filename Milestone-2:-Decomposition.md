# Decomposition
The original dataset includes the following columns: Competition Title, Competition Date, First name, Last name, Nation, Start Number, Rank, Qualification, Qualification 1, Qualification 2. Semifinal, Final, Category.

Since this data set only pertains to bouldering competitions, the "category" column is irrelevant. 

Results are in qualification, semi-final, and final columns. In some competitions, there are multiple groups for qualifications, and when that is the case the results were split in the data set to indicate which qualification group the climber was in. However, this distinction is of little use to us and the qualification columns will be concatenated during normalization.

Results in the data set are given in the format T_z_. T corresponds to top, which means the climber reached the top hold and finished the problem. z corresponds to zone, which means the climber reached the zone hold and partially finished the problem. The numbers before each correspond to how many tops or zones were reached, and numbers after signify how many attempts were taken. All of these values will be decomposed into separate attributes.

Here is our initial decomposition:

Comp name
City
Country
Start date
End date

First name
Last name
Origin

Start number
Rank in competition
Successful tops
Successful zones
Top attempts
Zone attempts


Entities: competition, climber, results