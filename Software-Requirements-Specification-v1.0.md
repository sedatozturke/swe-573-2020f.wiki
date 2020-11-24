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
* Users can register themselves using Sign Up page. Users will provide their information(name, email, password, country) for registeration.
* System will send an email to registered address for verification.
* Users can sign in by writing their credentials(email and password).
* If users forget their password, they can click the "forgot password?" button on log in page.
* After they write their registered email address, an email contains a link for resetting password will be sent.
* When they click the link, a page will open and asks their new password.
## Data Visualization
### Report Details
* Users shall click the “Show Report” button to at the end of each row of Reports list to open Report Details page.
* Report details shows the analytics for public responses.
* A pie chart shows the support for officials with positive or negative values.
* A pie chart shows the sentiment like anger, happiness.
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

# Tech Stack
* Python 3.7
* Django
* Tweepy
* PRAW
* Bootstrap v4
* PostgreSQL
