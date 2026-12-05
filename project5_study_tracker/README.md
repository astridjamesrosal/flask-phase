# Pando - Plan. Do. 
> A self-directed Flask Project for logging and tracking daily study sessions.

## Features
- Navigation Bar for navigating between pages
- Main Hub for showing either Empty Logs or display Study Sessions by Card
- Adding a Study Session with Subject, Start and End Time, Key Takeaways, and Productivity Rating
- Confirmation before Deletion of Session Log
- Rejects sessions where the end time isn't later than the start time

## Known Limitations
- There are no user accounts and the project runs on my computer locally since it isn't deployed
- Pando has no automated tests and was check by running the app locally


## Tech Stack
- Python / Flask
- SQLite
- Jinja2
- Vanilla CSS

## How to Run
1. Clone the repository
2. Navigate to `project5_study_tracker/`
3. Create a virtual environment: `python -m venv .venv`
4. Activate it: `.venv\Scripts\activate` (Windows) or `source .venv/bin/activate` (Mac/Linux)
5. Install dependencies: `pip install -r requirements.txt`
6. Create a `.env` file with: `SECRET_KEY=your_secret_key_here`
7. Run: `python session_app.py`
8. Open `http://127.0.0.1:5000` in your browser

## What I learned
- Implemented Flask Routing - Uses the @app.route() decorators to map URLs to Python functions that handles specific actions that the user requests.
- HTTP Request and Response Cycle - GET method request retrieves the pages and forms that require the user's input. POST method request submits the data acquired to the server where Flask will read it via request.form and it will process it first before redirecting.
- Implemented Separation of Python Files - session_app.py and database.py are separate in order to keep the maintenance and debugging of code easier. session_app.py handles all the routing and presentation of the website logic, while database.py handles the CRUD operations on SQLite.
- What I could improve is to never name route functions the same as imported database functions which causes naming conflicts.
- Learned the difference between client-side and server-side validation - Input validation has two working mechanisms. One is the client-side which is basically the browser checking the input against rules like required and min/max. But server-side validation applies when a user bypasses the browser's checks. Server-side validation is the second line of defense. For example: The browser's required attribute check runs before the add_session_route, so the server check remains as the second line of defense.
- get_session returns None instead of [] because a [] means an empty list, but get_session only returns a single session, so if it doesn't exist, then it should be None
- init_db() placement matters for WSGI imports vs script execution - I learned that there should only be one explicit call for init_db so that it would run regardless of how the study tracker app started. Whether through WSGI Imports or Local Execution through cloning.
- Converting text to datetime for validation - The time arrives as a text and my previous attempt to convert it to int using int() did not work. Instead, it is 'datetime.fromisoformat' that does the conversion. Through it we can compare real times and it rejects malformed text, which protects against a bypassed form. I stored them inside a variable that has different name from the start and end time variable names so that the original strings still go to the database and the format doesn't change. 
- Time Rule - The End Time must be later than the Start Time always. Equal times are rejected, and overnight sessions still work because each field has its own date selection.

## What I would add in the future
- Built-in session timer - A floating button that starts and stops a timer, automatically filling in start and end times on the add session form.
- We could also add Subject Goals Per Week
- We could also add a Table showing Productivity Chart based on the previous Productivity Ratings

## Deployment Note
- Pando was a smaller, reduced-scoped project originally built before Orchid. It served as my practice ground for core CRUD Operations which I carried forward into Orchid. After completing Orchid's pre deployment test, security hardening, and improved data handling, I returned to Pando and applied that discipline:  error handling, server-side validation, environment variable management, and user feedback through flash message. Pando was not deployed because Orchid serves as my main portfolio piece.

## Preview
![Empty Main Hub](static/Pando_Empty-Main-Hub.jpg)
![Main Hub](static/Pando_Main-Hub.jpg)
![Adding A Session](static/Pando_Add-Session.jpg)
![Delete Session Confirmation](static/Pando_Confirm-Delete.jpg)