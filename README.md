# Recipe Finder

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)

## Short description

A recipe search app built with plain HTML, CSS, and JavaScript. Search for a dish and browse matching recipes pulled from TheMealDB API.

## Technologies

HTML5, CSS3, JavaScript (Fetch API), TheMealDB API

## Features

- Search for meals by name
- Displays matching recipes as a list of results
- Click a result to view more details about that specific meal

## The process

This followed the same basic shape as other API-driven search projects: take user input, query a public API, and render the results. The main pieces were searching meals by the entered term, displaying the returned list, and handling a click on an individual result to show more detail for that meal.

## What I learned

- Querying a public recipe API and rendering the JSON response as a list of results
- Structuring separate functions for searching, displaying, and handling clicks on results, rather than one large handler
- Handling a "no results found" case gracefully
- Working with a food-focused API as an alternative to more common demo APIs

## How it can be improved

- Add a loading indicator while a search is in progress
- Cache recent searches so repeat lookups don't need a new request
- Add filtering by cuisine or category
- Add a details modal instead of navigating away for a single recipe

## How to run the project

1. Clone the repo
2. Open `index.html` directly in your browser
