Roster Database Project (Python for Everybody - Course 4)

This program builds a simple **SQLite database** from a JSON roster file.
It demonstrates how to connect Python, SQL, and JSON together -the same skills used in real data-engineering pipelines.

## How it works
1. Reads data from 'roster_data.json'
2. Creates a new database 'rosterdb.sqlite'
3. Builds and populates three tables:
   - 'User(id, name)'
   - 'Course)id, title)'
   - 'Member(user_id, course_id, role)'
4. Runs JOIN queries to combine data across tables

## Example Query
'''sql
SELECT User.name, Course, title, Member.role
FROM User
JOIN Member
JOIN Course
On User.id = Member.user_id AND Member.course_id = Course.id
ORDER BY User.name DESC, Course.title DESC, Member.role DESC
LIMIT2= 2;

Skills Practiced
*JSON parsing
*SQLite database design
*SQL JOIN operations
*Data persistence with Python

Files Included
*roster.py - Main program
*roster_daa.json - Input data file
*rosterdb.sqlite - Generated database

Final Output
Example result for Coursera grader:
XYZZY53566C696E61333

Author: Fred Shimfessel
Next Course: Capstone - Retrieving,
Processing, and Visualizing Data

