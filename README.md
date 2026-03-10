World's Oldest Businesses — SQL Analysis
What this project does
This project uses SQL to explore a dataset of the world's oldest businesses and uncover patterns across countries, continents and industries.

Question 1: What is the oldest business on each continent?
To answer this I needed to both combine tables and filter for the oldest year — but SQL won't let you filter on an aggregation like MIN() in the same query where you're selecting individual rows. To get around this I used two subqueries:
The first subquery joins the businesses and countries tables together so continent information is available alongside each business.
The second subquery calculates the earliest year founded per continent using MIN() and GROUP BY.
Both subqueries are then joined together, matching on continent and year founded — this ensures only the oldest business per continent makes it into the final result.

Question 2: Which continents have gaps in the data?
To find gaps in the data I combined the businesses and new_businesses tables using UNION ALL - this created one complete list of all businesses. 
I then used a left join from countries onto the new businesse list before filtering to keep only countries with no match. Ultamitly this is an anti join.
The result is then grouped by continent to give a count of countries with missing data. 

Question 3: Which business categorgies have lasted the longest?
This query required I join three tables together - businesses, countries, categories in order to prodcue the output reqired by DataCamp.

Limitations of Question 3:
The query actually doesn;t answer the question - it returnes what catagories have the oldest busienss not which categories produce long lived businesses. 
A better approach would be to count how many businesses per category exsists, calculate the average of those businesses and output the oldest example.

Better approach code:
SELECT cat.category,
    COUNT(*) AS total_businesses,
    AVG(2026 - b.year_founded) AS avg_age_years,
    MIN(b.year_founded) AS min_year_founded
FROM businesses b
JOIN categories cat
ON b.category_code = cat.category_code
GROUP BY cat.category
ORDER BY avg_age_years DESC;

Tools used
SQL (PostgreSQL)

Data
Tables: businesses, new_businesses, countries, categories

Author
Don North
