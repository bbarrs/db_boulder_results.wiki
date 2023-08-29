# Answering Questions

## Overview
In Milestone 1, we set out to identify a set of questions that could be answered with our bouldering data set:

1. Is there a home-field advantage: Are climbers more successful in competitions in their home country?
2. What is the correlation between start number and success in the competition?
3. Who are the winningest climbers in terms of finals appearances and ranks?
4. What competitions have the most successful tops? How does the difficulty of the competition affect the success of highly-ranked climbers?

Following the successful integration of a front-end leaderboard/client where the user is able to interact with the database through searches, we devised queries for each of these questions and included the results of these queries on our site. The components of this page are outlined as follows:

* [Development of Queries](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-2:-Answering-Questions#development-of-queries)
    * [Query 1](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-2:-Answering-Questions#query-1)
    * [Query 2](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-2:-Answering-Questions#query-2)
    * [Query 3](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-2:-Answering-Questions#query-3)
    * [Query 4](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-2:-Answering-Questions#query-4)
* [Raw Results](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-2:-Answering-Questions#raw-results)
* [Integration of Queries on Site](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-2:-Answering-Questions#integration-of-queries-on-site)
* [General Search Functionality for Answering Questions](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-2:-Answering-Questions#general-search-functionality-for-answering-questions)
* [Reflections](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-2:-Answering-Questions#reflections)

## Development of Queries
Each query underwent significant development and considerable time was put into each query to ensure that it satisfactorily answered the question at hand and provided interesting results that could be learned from.

### Query 1
In answering the question "Is there a home-field advantage: Are climbers more successful in competitions in their home country?", we first believed that it would be important to group by the nations that climbers are from and ensure that every country where a climber is from is included. We decided to first ensure that we could accurately determine if a climber was from the nation that a given competition was being held in. We also decided to use the `CONCAT` and `ROUND` functions to properly format the data. We developed the following query and got the following results:

```
SELECT c.climber_nation, CONCAT(ROUND(AVG(c.climber_nation = co.comp_country)*100,2),'%') AS home_pct, 
CONCAT(ROUND(AVG(c.climber_nation <> co.comp_country)*100,2),'%') AS away_pct
FROM climber c
JOIN comp_entry e ON c.climber_id = e.climber_id
JOIN competition co ON e.comp_id = co.comp_id
GROUP BY c.climber_nation
ORDER BY c.climber_nation;
```
<img width="202" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/fa5469fa-724b-4f90-9f92-0f53e4e1f7df">


This query revealed that we were indeed intended to group by climber country, but it was not imperative to include all countries. If a certain country had no climbers who were both from that country and also participated in a competition in that country, there was no need to include them in our data, as it would not reveal any information about a possible 'home-field' advantage. We thus added the following `HAVING` clause:

```
HAVING AVG(c.climber_nation = co.comp_country) > 0
```

This clause works since the expression within the average function will evaluate to 1 if the climber's nationality is equal to the competition country, and 0 otherwise. Thus, by taking the average across every row and ensuring that it's greater than 0, there must be at least one instance of a climber being from the nation of the competition that they're competing in.

We then decided to focus on finding average competition ranks as a metric for comparing competitions. The expression `ROUND(AVG(e.climber_rank),2) AS avg_comp_rank` was used to find the average competition rank for all climbers, but we also wanted to find the average competition rank for climbers when they are 'at home'. As such, we consulted ChatGPT for a method of doing so, and it recommended the `CASE` expression. While the example ChatGPT provided was not very useful as it was not aware of the composition of our database, we used [documentation](https://www.w3schools.com/sql/sql_case.asp) for `CASE` to understand its functionality. As such, we developed a method for finding the average rank in 'home' competitions, which can be seen in our final query:

```
SELECT c.climber_nation, CONCAT(ROUND(AVG(c.climber_nation = co.comp_country)*100,2),'%') AS home_adv_pct,
ROUND(AVG(CASE WHEN c.climber_nation = co.comp_country THEN e.climber_rank END),2) AS `avg_home_adv_rank`,
ROUND(AVG(e.climber_rank),2) AS `avg_comp_rank`
FROM climber c
JOIN comp_entry e ON c.climber_id = e.climber_id
JOIN competition co ON e.comp_id = co.comp_id
GROUP BY c.climber_nation
HAVING AVG(c.climber_nation = co.comp_country) > 0 # There must be at least one instance of a climber from nation of competition they're competing in
ORDER BY AVG(c.climber_nation = co.comp_country) DESC, c.climber_nation;
``` 

### Query 2
The second question, "What is the correlation between start number and success in the competition?", was relatively straightforward. We knew that we had to account for every start number (and thus group by start number). We also thought that average rank was a good measurement for success in the previous query and decided to employ it again. To provide some more nuance to our query, we counted the number of times the start number was used for a competition and the minimum and maximum ranks of any climber when given that start number in a competition. We ended up with the following query:

```
SELECT e.start_number, COUNT(e.climber_rank) AS entries, ROUND(AVG(e.climber_rank), 2) AS avg_rank, MIN(e.climber_rank) AS min_rank, MAX(e.climber_rank) AS max_rank
FROM comp_entry e
GROUP BY e.start_number
ORDER BY e.start_number;
```

### Query 3

To answer the question "Who are the winningest climbers in terms of finals appearances and ranks?" we had to determine how "winningest" was measured. We decided to do few measurements including finals appearances, final appearance percentage, and average rank. Since MySQL doesn't allow compounded aggregate statements, we used a subquery to aggregate the "win count" for each climber (how many times they had rank 1). We then found "win percentage" by dividing "win count" by the number of entries the climber had. Average rank was calculated using the AVG aggregate statement for each entry.

```
SELECT c.climber_first, c.climber_last, climber_nation, COUNT(e.climber_rank) AS `entries`, IFNULL(a.win_count, 0) AS `wins`,
CONCAT(ROUND(IFNULL(a.win_count,0)/COUNT(e.climber_rank)*100,2),'%') AS `win_pct`, 
ROUND(AVG(e.climber_rank),2) AS `avg_rank` 
FROM climber c JOIN comp_entry e USING (climber_id)
LEFT JOIN (
	SELECT climber_id, COUNT(e2.climber_rank) AS win_count 
    FROM climber c2 JOIN comp_entry e2 USING (climber_id)
	WHERE climber_rank = 1 GROUP BY c2.climber_id
) a USING (climber_id)
GROUP BY c.climber_id
ORDER BY `wins` DESC, avg_rank;
```

### Query 4
The final query was developed to answer the questions "What competitions have the most successful tops? How does the difficulty of the competition affect the success of highly-ranked climbers?" Since this is a two-part question, we decided to tackle part one first and figure out what competitions have the most successful tops (and conversely, what competitions could be considered harder with less successful tops). We recognized that not all competitions have the same number of top attempts, so we decided to measure success with a top success rate, wherein the number of tops would be divided by the number of top attempts. We also knew that we wanted to summate all tops and top attempts for any one competition, so we had to group by competition ID. We ended up with the following query and following results:

```
SELECT c.comp_name, SUM(r.tops) AS total_tops, SUM(r.top_attempts) AS total_top_attempts, SUM(r.tops) / SUM(r.top_attempts) AS top_success_rate
FROM results r
JOIN comp_entry e ON r.entry_id = e.entry_id
JOIN competition c ON e.comp_id = c.comp_id
GROUP BY e.comp_id
ORDER BY top_success_rate DESC;
```

<img width="472" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/b9977af1-39fd-4e70-b149-d3c0d58c76c4"> 

These results looked good, so we decided to move on to the next step -- determining how the difficulty of the competition affects the success of highly-ranked climbers. We weren't immediately sure how to proceed. We wanted to use average competition rank of climbers as a metric for success again, only choosing climbers who are far above the average rank. But, we weren't sure how to introduce this notion of a "highly-ranked" climber without completely congesting our query and making it unreadable. We decided to once again consult ChatGPT, who taught us about MySQL's `WITH` clause. Essentially, the `WITH` clause helps you write readable SQL queries and break complex calculations into logical steps. This is exactly what we needed. We decided to look at MySQL's documentation for the [`WITH`](https://dev.mysql.com/doc/refman/8.0/en/with.html) clause, and realized that we could first create an entirely separate `SELECT` statement for highly-ranked climbers and test it out before even implementing it with our previous query. As such, we devised this additional query:

```
SELECT c.climber_id, AVG(e.climber_rank) AS avg_rank
FROM comp_entry e
JOIN climber c ON e.climber_id = c.climber_id
GROUP BY c.climber_id
HAVING avg_rank <= 0.4*(SELECT AVG(climber_rank) FROM comp_entry) # arbitrary threshold
```

<img width="121" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/580fb8a5-c352-4b2a-98be-ab33f9be9307"> 


This query did exactly what we needed -- it filtered out any climbers who did not have a rank better than our set threshold, which was 0.4 times the average climber rank across all entries. Although this threshold was arbitrary, it seemed reasonable and provided reasonable results.

We then decided to use a `WITH` clause to put both queries together. We also needed to then query for the tops and top attempts of these highly-ranked climbers, but quickly recognized that all climbers in this named temporary result set were considered highly-ranked, and thus we could simply check the IDs of each climber and see if they were in our CTE. This gave us our final query:

```
WITH best_climbers AS (
    SELECT c.climber_id, AVG(e.climber_rank) AS avg_rank
    FROM comp_entry e
    JOIN climber c ON e.climber_id = c.climber_id
    GROUP BY c.climber_id
    HAVING avg_rank <= 0.4*(SELECT AVG(climber_rank) FROM comp_entry) # arbitrary threshold
)

SELECT c.comp_name, SUM(r.tops) AS total_tops,SUM(r.top_attempts) AS total_top_attempts, SUM(r.tops) / SUM(r.top_attempts) AS total_top_success_rate,
SUM(CASE WHEN bc.avg_rank IS NOT NULL THEN r.tops ELSE 0 END) AS elite_tops,
SUM(CASE WHEN bc.avg_rank IS NOT NULL THEN r.top_attempts ELSE 0 END) AS elite_top_attempts,
SUM(CASE WHEN bc.avg_rank IS NOT NULL THEN r.tops ELSE 0 END) / SUM(CASE WHEN bc.avg_rank IS NOT NULL THEN r.top_attempts ELSE 0 END) AS elite_top_success_rate
FROM results r
JOIN comp_entry e ON r.entry_id = e.entry_id
JOIN competition c ON e.comp_id = c.comp_id
LEFT JOIN best_climbers bc ON e.climber_id = bc.climber_id
GROUP BY e.comp_id
ORDER BY total_top_success_rate DESC;
```

## Raw Results
Here are the raw results of each query, as displayed in MySQL WorkBench.

Query 1:     
<img width="371" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/6fa78e41-567f-4fc6-9e7c-284ff0ce0ccc"> 

Query 2:   
<img width="288" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/6715118e-a8a3-423a-9f7f-7e234231bcbc"> 

Query 3:   
<img width="414" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/205b8c40-4061-4cab-ad4c-3428abc6a572">  

Query 4:    
<img width="777" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/a2bf30be-81fe-4413-b37c-ecc31c47817c">  

## Integration of Queries on Site
Now that our queries successfully answered the questions we identified in Milestone 1, we wanted to display their results on our newly-developed front-end leaderboard site. Using HTML, CSS, and PHP, we created a page for each query, giving them their own identify names. The PHP files for each query can be seen by clicking on their respective link.

[Home-Field Advantage](https://github.com/bbarrs/db_boulder_results/blob/main/frontend/query1.php):   
<img width="1216" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/60b5fceb-2115-460b-99ba-aedaf960a104"> 

[Start Number Success](https://github.com/bbarrs/db_boulder_results/blob/main/frontend/query2.php):   
<img width="1410" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/8da457e3-b0de-4621-bf83-7cf82dc1fd71"> 

[Winningest Climbers](https://github.com/bbarrs/db_boulder_results/blob/main/frontend/query3.php):     
<img width="1410" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/df7dd886-1866-4277-9a7b-1b7cb1a6d030"> 

[Competition Difficulty](https://github.com/bbarrs/db_boulder_results/blob/main/frontend/query4.php):    
<img width="1410" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/071c7707-588b-4349-bdc5-c98c3a79a1e3"> 

## General Search Functionality for Answering Questions
Beyond these four queries, we developed three search pages -- Search by Competition, Search by Climber, and a main Search for Results page -- that are extensively documented [here](https://github.com/bbarrs/db_boulder_results/wiki/Milestone-4-%E2%80%90-Task-1:-Database-Features-and-Enhancements#php-front-end-development). These search pages were excellent in answering questions, as the user is able to search using their own keywords. Although there are only three queries across these three pages, the usage of search fields is akin to a `WHERE` clause, in which the user designates some sort of constraint on at least one attribute (for example, the competition name must contain "youth" in it). As such, these pages are also used for answering questions, even if they weren't one of the four that we initially posed.

## Reflections
Beyond the process of database structure and design as well as the development of a front-end, it was particularly rewarding to actually use our database to draw conclusions about bouldering. We both have a shared interest in the sport and find IFSC sport climbing as a whole to be entertaining yet at times ambiguous with respect to its operation. Previous to this project, we had not known if there truly was an advantage in competing earlier than other climbers or if home advantage was more than a phenomenon in traditional sports. By not only decomposing the data in such a way so that these questions could be answered but also actually unearthing the answers to these questions with complex queries, we both feel as if a new avenue of learning has been shared with us. As a final reflection, it would be particularly interesting to go a step further and analyze our queries with external data visualization and analytics tools -- in this sense, we can be certain that our interpretations aren't wrong and can even discover correlations between different attributes to a degree of extreme confidence.
