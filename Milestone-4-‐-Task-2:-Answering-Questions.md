Is there a home-field advantage: Are climbers more successful in competitions in their home country?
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

What is the correlation between start number and success in the competition?
```

```

Who are the winningest climbers in terms of finals appearances and ranks?
```

```
What competitions have the most successful tops?
```

```

How does the difficulty of the competition affect the success of highly-ranked climbers?
```

```