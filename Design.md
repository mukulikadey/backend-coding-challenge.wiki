# Coveo Backend Coding Challenge : Design

## Summary
This application was inspired by the coveo backend challenge. It allows you to make searches of cities based on different optional query parameters: name, population, latitude, and longitude.

## Data extraction
The provided tsv file had the data for different cities. 
1. Converted the tsv file to a json file so that it is easy to parse through.
2. Created the indexer, _search_indexer.json_, which is a list of dictionary objects, with only the keys of interest (ie. name, population, latitude, and longitude) and its corresponding values.

## Queries
All query parameters were made optional, so that the user can freely search with one or more parameters. The only constraint is that, it must have at least one query parameter, in order to have a successful search. 

## Scoring
Once the index is generated and the values of the query parameters is received, the search results are displayed in decreasing order with respect to that object's score.
1. Calculate score for numeric query parameters: 

In order to generate a score between 0 and 1 for numeric query parameters, I normalized the data by computing the following formula: 
`score = (1 - abs(actual_num - query_num) / max_num) if (max_num != 0) else 0`

2. Calculate score for names:

In python, they have a library called SequenceMatcher, which essentially checks how similar two strings are to each other.
The ratio method computes the actual score for the similarity. Higher the score, the more similar it is. 

3. Average of scores:

Depending on which query parameters the user used to make the search, I take an average of all scores for each parameter, to give each city object an overall score, for that _(query, document)_ pair. Once the average is computed for each pair for that query, I display all results with scores higher than 0.5 in descending order. 

