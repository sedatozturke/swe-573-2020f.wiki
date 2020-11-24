# Functional Requirements
## Authorization
* All users must have a registered email address and password in order to access the application.
* Users can register themselves using Sign Up page. Users will provide their information(name, email, password, country) for registeration.
* System will send an email to registered address for verification.
* Users can sign in by writing their credentials(email and password).
* If users forget their password, they can click the "forgot password?" button on log in page.
* After they write their registered email address, an email contains a link for resetting password will be sent.
* When they click the link, a page will open and asks their new password.
## Communicating with Data Sources
* Tweets in selected hashtags, answers to the officials of selected country are primary data source from Twitter.
* Texts in selected subreddits will be the primary data source from Reddit.
* Application will communicate with data sources only when there is a report generation request. 
## Generating Reports
* User will trigger a report generation job.
* Users can query with keywords.
* Users can filter by date range.
* Users can filter data by country, gender, and age.
* Reports will be generated asynchronously. It is not necessary to wait to job until its finished.
* Data on the reports will be stored on database in order to track historical data.
## Data Visualization
* There will be a dashboard for historical data.
* In this dashboard, charts and tables will be used for showing the historical data of reports.
* Each report will also contain graphs and tables.
# Non-Functional Requirements
* Reports should be generated in 1 minute.
* Database connection should be secure against SQL injections.
* Generating Reports should not block the main application thread

# Technological Stack
* Python 3.7
* Django
* Tweepy
* PRAW
* Bootstrap v4
* PostgreSQL
