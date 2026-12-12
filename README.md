# Hospital Quality Explorer
 
A Flask app for exploring the CMS Hospital Quality database. The schema is
`hospital_3nf`, built from `Project_1.sql`.

## Features

Hospital Quality Explorer provides a web interface for exploring and managing CMS hospital quality data across 5,428 hospitals.

- **Hospital Search:** Search by hospital name, city, or ZIP code and filter by state.
- **Sorting and Pagination:** Sort hospitals by overall rating or reported measure counts across the full dataset, with 50 hospitals per page.
- **Hospital Details:** View hospital information, quality measurements, and category-specific results.
- **Analytics:** Explore five analytical sections covering measure counts, hospital ratings, HVBP scores, national comparisons, and HCAHPS star ratings.
- **CRUD Operations:** Create, read, update, and delete temporary hospitals, quality groups, and measure results.
- **Data Protection:** Restrict write operations to test hospitals with IDs beginning with `TEST_`, protecting the original CMS data.

## Contributors

- **Rachita Sharma:** Initial Flask application, routes, HTML templates, hospital pages, and category-validation triggers.
- **Prathyusha Sodabathula:** PostgreSQL schema and data import, SQL functions and validation, Flask search and sorting improvements, analytics corrections, CRUD safeguards, and testing.

## Requirements
 
- Python 3.9+ (https://www.python.org/downloads/)
- PostgreSQL 14+, with `Project_1.sql` already run. That script builds and
  fills the `hospital_3nf` schema from the raw CMS CSV tables.
  (https://www.postgresql.org/download/)
 
## Setup
 
1. Install the packages:
   ```
   pip install -r requirements.txt
   ```
 
2. Set your database info as environment variables:
   ```
   export HOSPITAL_DB_HOST=localhost
   export HOSPITAL_DB_PORT=5432
   export HOSPITAL_DB_NAME=postgres
   export HOSPITAL_DB_USER=postgres
   export HOSPITAL_DB_PASSWORD=yourpassword
   ```
 
3. Make sure `Project_1.sql` has already run once on your database, and that
   the raw CMS tables in `public` were imported first.
 
## Running
 
```
python app.py
```
 
Open http://127.0.0.1:5000 in a browser.
 
## Files
 
- `app.py` - the database functions and Flask routes
- `db.py` - the connection settings and connection function
- `templates/` - the HTML pages
- `requirements.txt` - the two packages this needs
 
## Notes on the schema
 
- Everything lives in `hospital_3nf`, not `public`.
- Most number-looking fields (score, comparison, HVBP domain scores) are
  stored as TEXT, because that's how the real CMS data comes in. The
  analysis queries check each value with a regex before converting it to a
  number.
- There's a stored procedure, `add_measure_result`, that checks the
  facility, measure, and period all exist and that the score is a valid
  number before inserting a row.
- Two functions handle the scoring math: `hospital_avg_score_by_category`
  averages a hospital's scores per category instead of blending every
  category into one meaningless number, and `avg_hospital_rating_by_state`
  gets the average rating for a state.
- Four triggers (one each on complication, HCAHPS, timely care, and
  unplanned visit detail tables) make sure a row can only go into a detail
  table if its measure's category actually matches that table.
- There's no detail table for the INFECTION category yet. Adding a result
  for an infection measure still saves the main `measure_result` row, but
  there's nowhere to put the infection-specific fields until that table
  exists.
