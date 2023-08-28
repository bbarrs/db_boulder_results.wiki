Is there a home-field advantage: Are climbers more successful in competitions in their home country?
```
SELECT c.climber_nation, CONCAT(ROUND(AVG(c.climber_nation = co.comp_country)*100,2),'%') AS home_adv_pct,
ROUND(AVG(CASE WHEN c.climber_nation = co.comp_country THEN e.climber_rank END),2) AS `avg_home_adv_rank`,
ROUND(AVG(e.climber_rank),2) AS `avg_comp_rank`
#,IFNULL(a.win_count, 0) AS `wins`, CONCAT(ROUND(IFNULL(a.win_count,0)/COUNT(e.climber_rank)*100,2),'%') AS `win_pct`
# avg rank of home.adv climbers compared to avg rank of competition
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
ORDER BY climber_last, climber_nation, `wins` DESC;
```
What competitions have the most successful tops?
```

```

How does the difficulty of the competition affect the success of highly-ranked climbers?
```

```