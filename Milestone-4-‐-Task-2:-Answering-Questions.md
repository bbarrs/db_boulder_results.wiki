# Answering Questions

## Overview
In Milestone 1, we set out to identify a set of questions that could be answered with our bouldering data set:

1. Is there a home-field advantage: Are climbers more successful in competitions in their home country?
2. What is the correlation between start number and success in the competition?
3. Who are the winningest climbers in terms of finals appearances and ranks?
4. What competitions have the most successful tops? How does the difficulty of the competition affect the success of highly-ranked climbers?

Following the successful integration of a front-end leaderboard/client where the user is able to interact with the database through searches, we devised queries for each of these questions and included the results of these queries on our site. The components of this page are outlined as follows:

* Development of Queries and Raw Results
    * Query 1
    * Query 2
    * Query 3
    * Query 4
* Integration of Queries on Site
    * Home-Field Advantage
    * Start Number Success
    * Winningest Climbers
    * Competition Difficulty
* General Search Functionality for Answering Questions
    * DAN can you just talk about how the main search page, search by climber, and search by competition allow for user-input and additional querying and whatnot
* Reflections

## next sect

Is there a home-field advantage: Are climbers more successful in competitions in their home country?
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

What is the correlation between start number and success in the competition?
```
SELECT e.start_number, COUNT(e.climber_rank) AS entries, ROUND(AVG(e.climber_rank), 2) AS avg_rank, MIN(e.climber_rank) AS min_rank, MAX(e.climber_rank) AS max_rank
FROM comp_entry e
GROUP BY e.start_number
ORDER BY e.start_number;
```

Who are the winningest climbers in terms of finals appearances and ranks?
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
What competitions have the most successful tops? How does the difficulty of the competition affect the success of highly-ranked climbers?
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