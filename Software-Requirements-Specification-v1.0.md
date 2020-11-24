# Glossary
* API: Application Programming Interface
* Report: A graphical representation of an analysis.
* Data Source: A point that application will search on Twitter or Reddit.
* Response Analysis: Analysis of responses to specific announcements.
* Comment Analysis: Analysis of discussions on a topic.
* Hashtag Analysis: Analysis of tweets on a specific hashtag.
* Topic Analysis: Analysis of general topic names.
* Free Text: An input which allows alphanumeric texts.
* Max Weight: Maximum number of features that a data source can effect to a result.

# Functional Requirements
## Authentication
### Login Page
* Application opens with a login page.
* All users must have a registered email address and password in order to access the application.
* Users must enter their registered email and password.
* Users shall click the login button in order to send a login request.
* If the provided email and password matches with any user in users list, application must resume to the main dashboard screen.
* If provided email and password does not match with any user in users list, an error must shown to the user. Says “Incorrect email or password”.
* If a user does not remember his/her password, user shall click the “forgot password?” button in order to start “reset password” flow.
* If a user does not have a registered account, user shall click the “sign up” button to start “create account” flow.
### Account Creation
* In account creation page, there are 4 inputs must be filled: Username, Email, Password, Password Confirmation.
* Username may include alphanumeric characters and must be between 5-24 characters.
* Email should be a valid email.
* Password may include alphanumeric characters and must be between 6-32 characters.
* Password confirmation value should be exactly same with password input.
* Password and Password Confirmation inputs are secure texts, so it should hides the values with dots.
* If every input is checked and valid, Sign up button must become clickable.
* User shall send a sign up request by clicking Sign up button.
* When request is sent, application must redirect to login page.
### Reset Password
* In "Forgot Password?" page, there is only one input: Email.
* User shall enter a valid email.
* “If your email is registered, a link for resetting password will be sent.” message will be shown after submitting email.
* Users shall open their email and click the reset password link.
* Users will be redirected to reset password page after clicking the link.
* This screen has two password inputs. New Password and password confirmation.
* User shall enter these inputs with same rules on account creation.
* New password will be set after clicking submit button.
* User will be redirected to login page after resetting password.
## Panel
### Dashboard
* Dashboard is the main page of our application.
* There is a menu on the left of every page and there is a header on the top of every page.
* Menu has 3 main sections: Dashboard, Data Sources, Reports.
* Dashboard shows 4 statistics with numbers: Reports Generated, Data Sources, Words Processed, Users.
* Dashboard shows 1 statistic with pie chart. Twitter vs Reddit, total processed word count.
* Dashboard shows 1 statistic as a list: Most used data sources.
### Data Source
* Data source page shows a list.
* Each row of this list shows a data source.
* Each column of this list shows features of data sources.
* Features are Data Source Type, Analysis Type, Name, Max Weight, Tag.
* Data Source Type can be Twitter and Reddit.
* Analysis Type can be Response, Hashtag, Comment, Topic.
* Name is the account, subreddit or hashtag where this source will be searched.
* Max Weight is the maximum number of feature that data source can effect.
* Tag is the name for classifying sources.
* Users shall create a data source by clicking create data source button.
* A modal will be opened after user clicks the create data source button.
* Modal contains 5 inputs. All of them are necessary fields.
* Data Source Type and Analysis Type are selectable list fields.
* Name is free text.
* Max weight is number.
* Tag is free text.
* User shall fill the inputs and click the submit button to create a new data source.
* List is updated after creating new data source.
### Reports
* Reports page shows reports list.
* Each row of this shows info about a report.
* Each column of this list shows features of reports.
* Features are id, Name, Date, Duration, Number of Data Sources, Purpose, Type and Status.
* Clicking “Create Report Job” opens a form modal.
* Modal contains 4 inputs.
* Users shall enter the name of the report.
* Users shall select the Tag for selecting data sources.
* Users shall select an Analysis Purpose. The only option is “Sentiment Detection” for now.
* Users shall select a Type for report. Options are: Batch and Historical.
* Users shall select a date range for the report.
* Users shall click the create job button to start a report generation job.
## Data Visualization
### Report Details
* Users shall click the “Show Report” button to at the end of each row of Reports list to open Report Details page.
* Report details shows the analytics for public responses.
* A pie chart shows the support for officials with positive or negative values.
* A pie chart shows the sentiments like anger, happiness.
* A bar chart shows the number of responses to topics, hashtags or tweets.
* A list shows the most populated data sources.
* A list shows the most used words.
### Generating Reports
#### Batch Reports
* Batch reports focuses on the data sources.
* Connects data sources via Twitter and Reddit API
* Gets the texts and starts analyzing the sentences using a dictionary from data sources.
* Every data source has its parameters provided by user.
* Outputs of the analysis will be recorded to database as a JSON format and metadata.
* Report Detail page will interpret these JSON file and metadata to show a graphical report.
#### Historical Reports
* Historical reports focuses on the generated reports.
* Historical reports searches the past generated reports within the date range.
* Historical reports combines past generated reports data and shows with time info.

# Non-Functional Requirements
* Reports should be generated in less than 10 minutes. 
* Database connection should be secure against SQL injections.
* Generating reports should not block the usage of application.
* Application should be compatible with working in a containerized environment.
* Application should not violate any GDPR rule.
* Application must not profile any user when analyzing. All data must stay anonymous.

# Scenarios
1. User provides registered email and password incorrectly and fails to log in.
2. User forgots his/her password and resets their password using reset password flow.
3. User has not any registered email, creates an account. 
4. User provides registered email and password correctly and successfully logs in.
5. Authenticated user can display statistics about application usage on dashboard.
6. Authenticated user can display recorded data sources in data sources list.
7. Authenticated user can display generated reports in reports list.
8. Authenticated user can generate a report using report generation form.
9. Authenticated user can create a data source using data source creation form.
10. Authenticated user can display report details by clicking a report on the report list.

# Tech Stack
* Python 3.7
* Django
* Tweepy
* PRAW
* Bootstrap v4
* PostgreSQL

# Mockups
Mockup drawings can be accessed through main directory of this repository.
