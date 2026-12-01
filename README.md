# Netflix Movies and TV Shows Analysis using Advanced SQL (PostgreSQL)

Project Overview

This project focuses on analyzing Netflix Movies and TV Shows data using Advanced SQL queries in PostgreSQL.

The main objective is to explore the Netflix dataset and solve 15 real-world business problems to gain useful insights about Netflix content, including movies, TV shows, ratings, countries, genres, directors, actors, and release years.

Tools and Technologies Used

- PostgreSQL
- pgAdmin 4
- SQL

Dataset Description

The dataset contains information about Netflix movies and TV shows, including:

- Show ID
- Type (Movie or TV Show)
- Title
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Listed In (Genre)
- Description

Database Table Creation

DROP TABLE IF EXISTS Netflix;

CREATE TABLE Netflix (
    show_id VARCHAR(6),
    type VARCHAR(10),
    title VARCHAR(150),
    director VARCHAR(208),
    casts VARCHAR(1000),
    country VARCHAR(150),
    date_added VARCHAR(50),
    release_year INT,
    rating VARCHAR(10),
    duration VARCHAR(15),
    listed_in VARCHAR(150),
    description VARCHAR(250)
);

SELECT * FROM Netflix;

15 Business Problems and SQL Solutions

1. Count the Number of Movies vs TV Shows

SELECT
    type,
    COUNT(*) AS total_content
FROM Netflix
GROUP BY type;

2. Find the Most Common Rating for Movies and TV Shows

SELECT
    type,
    rating
FROM (
    SELECT
        type,
        rating,
        COUNT(*),
        RANK() OVER (
            PARTITION BY type
            ORDER BY COUNT(*) DESC
        ) AS ranking
    FROM Netflix
    GROUP BY 1, 2
) AS t1
WHERE ranking = 1;

3. List All Movies Released in a Specific Year (2020)

SELECT *
FROM Netflix
WHERE
    type = 'Movie'
    AND release_year = 2020;

4. Find the Top 5 Countries with the Most Content on Netflix

SELECT *
FROM (
    SELECT
        UNNEST(STRING_TO_ARRAY(country, ',')) AS country,
        COUNT(*) AS total_content
    FROM Netflix
    GROUP BY 1
) AS t1
WHERE country IS NOT NULL
ORDER BY total_content DESC
LIMIT 5;

5. Identify the Longest Movie

SELECT *
FROM Netflix
WHERE type = 'Movie'
ORDER BY SPLIT_PART(duration, ' ', 1)::INT DESC;

6. Find Content Added in the Last 5 Years

SELECT *
FROM Netflix
WHERE
    TO_DATE(date_added, 'Month DD, YYYY')
    >= CURRENT_DATE - INTERVAL '5 years';

7. Find All Movies and TV Shows by Director 'Rajiv Chilaka'

SELECT *
FROM Netflix
WHERE director ILIKE '%Rajiv Chilaka%';

8. List All TV Shows with More Than 5 Seasons

SELECT *
FROM Netflix
WHERE
    type = 'TV Show'
    AND SPLIT_PART(duration, ' ', 1)::NUMERIC > 5;

9. Count the Number of Content Items in Each Genre

SELECT
    UNNEST(STRING_TO_ARRAY(listed_in, ',')) AS genre,
    COUNT(*) AS total_content
FROM Netflix
GROUP BY 1;

10. Find Each Year and the Average Number of Content Releases by India on Netflix. Return the Top 5 Years.

SELECT
    country,
    release_year,
    COUNT(show_id) AS total_release,
    ROUND(
        COUNT(show_id)::NUMERIC /
        (
            SELECT COUNT(show_id)
            FROM Netflix
            WHERE country = 'India'
        )::NUMERIC * 100,
        2
    ) AS avg_release
FROM Netflix
WHERE country = 'India'
GROUP BY country, 2
ORDER BY avg_release DESC
LIMIT 5;

11. List All Movies That Are Documentaries

SELECT *
FROM Netflix
WHERE listed_in LIKE '%Documentaries%';

12. Find All Content Without a Director

SELECT *
FROM Netflix
WHERE director IS NULL;

13. Find How Many Movies Actor 'Salman Khan' Appeared in During the Last 10 Years

SELECT *
FROM Netflix
WHERE
    casts ILIKE '%Salman Khan%'
    AND release_year > EXTRACT(YEAR FROM CURRENT_DATE) - 10;

14. Find the Top 10 Actors Who Have Appeared in the Highest Number of Movies Produced in India

SELECT
    UNNEST(STRING_TO_ARRAY(casts, ',')) AS actor,
    COUNT(*)
FROM Netflix
WHERE country = 'India'
GROUP BY 1
ORDER BY 2 DESC
LIMIT 10;

15. Categorize Content Based on the Keywords 'Kill' and 'Violence'

Label content containing these keywords as 'Bad' and all other content as 'Good'. Count how many items fall into each category.

SELECT
    category,
    type,
    COUNT(*) AS content_count
FROM (
    SELECT
        *,
        CASE
            WHEN description ILIKE '%kill%'
              OR description ILIKE '%violence%'
            THEN 'Bad'
            ELSE 'Good'
        END AS category
    FROM Netflix
) AS categorized_content
GROUP BY 1, 2
ORDER BY 2;

SQL Concepts Used

- SELECT Statement
- WHERE Clause
- GROUP BY
- ORDER BY
- DISTINCT
- COUNT() Aggregate Function
- RANK() Window Function
- Subqueries
- CASE Statement
- STRING_TO_ARRAY()
- UNNEST()
- SPLIT_PART()
- ILIKE and LIKE Operators
- Date and Time Functions
- Type Casting
- Aggregate Functions

Project Workflow

1. Created a Netflix database table using PostgreSQL.
2. Imported the Netflix dataset into the table.
3. Explored the dataset using basic SQL queries.
4. Identified 15 business problems.
5. Developed SQL queries to solve each problem.
6. Used advanced SQL functions to extract meaningful insights.

Project Objective

The objective of this project is to demonstrate practical knowledge of SQL and PostgreSQL by analyzing Netflix Movies and TV Shows data and solving real-world business questions.

Conclusion

This project helped develop practical SQL skills through data exploration, data analysis, aggregation, filtering, subqueries, window functions, and string manipulation.

It demonstrates how SQL can be used to analyze large datasets and generate meaningful business insights.

---

Project: Netflix Movies and TV Shows Analysis
Database: PostgreSQL
Tool: pgAdmin 4
Language: SQL


    



