# Data_projects_TripleTen

🎬 Movie & TV Show Data Analysis with Pandas
📌 Project Overview

This project explores a dataset containing movies and TV shows along with their actors, genres, and IMDb ratings. Using the Python pandas library, the project demonstrates how to clean messy data, perform exploratory data analysis, and build reusable functions to retrieve insights from the dataset.

The goal of this project was to practice real-world data analysis workflows, including data cleaning, filtering, aggregation, and function creation for reusable queries.

🚀 Features

This project includes several key data analysis tasks:

🧹 Data Cleaning

Fixed inconsistent column names

Removed unnecessary whitespace

Corrected encoding issues in actor names

🔎 Data Exploration

Identified highly rated movies and shows

Filtered content by IMDb score thresholds

Extracted unique titles with top ratings

👤 Actor Analysis

Corrected actor name encoding issues

Retrieved all movies and shows featuring a specific actor

🎬 Movie Insights

Created reusable functions to:

Retrieve top rated movies above a user-defined score

Find top movies from a specific decade

List all actors in a specific title

Categorize titles by IMDb rating quality

🛠 Tools & Technologies

Python 3

Pandas

Jupyter Notebook / Python Script

CSV dataset

⚙️ Installation & Setup
System Requirements

Python 3.8+

pandas 1.3+

Jupyter Notebook (optional)

🗺 Future Improvements (Roadmap)
Improve Genre Analysis

Fix genre parsing using ast.literal_eval() to convert the string genre list into a true Python list to enable deeper genre analytics.

Add Visualization

Implement Matplotlib or Seaborn charts to visualize:

IMDb score distributions

Top genres

Rating trends by decade

Build Interactive Dashboard

Integrate the dataset with Streamlit to create an interactive movie explorer where users can:

Search titles

Filter by rating

Explore actors and genres

Improve Data Validation

Add data validation checks using pandas schema validation to automatically detect malformed or missing data.

Create API Access

Expose dataset queries through a FastAPI backend so users can query actors, titles, and ratings programmatically.
👨‍💻 Author

Daniel H

Aspiring Data Analyst / Data Scientist passionate about working with real-world datasets and uncovering insights through data.
