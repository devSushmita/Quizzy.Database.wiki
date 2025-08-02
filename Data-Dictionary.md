<html>
<body>
<h2>🧑‍💼 <code inline="">tblUsers</code></h2>

Column | Type | Description
-- | -- | --
id | int | Primary key. Unique user identifier.
firstname | varchar(128) | User's first name
lastname | varchar(128) | User's last name
role_id | int | Foreign key to tblRoles.id
email | varchar(255) | User's email address (must be unique)
password | varchar(64) | Hashed password for authentication
created_at | timestamp | Timestamp when the user was created
updated_at | timestamp | Timestamp when the user was last updated


<h3>🔗 Relationships</h3>
<ul>
<li>
<p><code inline="">role_id</code> → <code inline="">tblRoles.id</code></p>
</li>
<li>
<p>Referenced by: <code inline="">tblTopics</code>, <code inline="">tblQuiz</code>, <code inline="">tblQuestions</code>, <code inline="">tblOptions</code>, <code inline="">tblSubmissions</code>, <code inline="">tblErrorLogs</code> (via <code inline="">created_by</code>, <code inline="">updated_by</code>, <code inline="">user_id</code>)</p>
</li>
</ul>
<h3>📝 Notes</h3>
<ul>
<li>
<p>Users can have different roles (Admin, Instructor, Student, etc.)</p>
</li>
<li>
<p>Used to track ownership and audit changes in many tables.</p>
</li>
</ul>
</body>
</html>

<html>
<body>
<h2>🏷️ <code inline="">tblRoles</code></h2>

Column | Type | Description
-- | -- | --
id | int | Primary key for each role
name | varchar(64) | Role name (e.g., Admin, User)

<ul>
<li>
<p><strong>Purpose</strong>: Defines access control or user privileges in the system.</p>
</li>
<li>
<p><strong>Referenced by</strong>: <code inline="">tblUsers.role_id</code> (foreign key)</p>
</li>
</ul>
</body>
</html>

<html>
<body>
<h2>📝 <code inline="">tblTopics</code></h2>

Column | Type | Description
-- | -- | --
id | int | Primary key (Topic ID)
name | varchar(64) | Topic name (e.g., Java, SQL, Aptitude)
created_at | timestamp | Timestamp when topic was created
updated_at | timestamp | Timestamp when topic was last updated
created_by | int | FK to tblUsers.id (created by user)
updated_by | int | FK to tblUsers.id (last edited by)

<ul>
<li>
<p><strong>Used In</strong>: <code inline="">tblQuiz</code>, <code inline="">tblQuestions</code></p>
</li>
<li>
<p><strong>Purpose</strong>: Categorizes quizzes and questions for filtering and tagging</p>
</li>
</ul>
</body>
</html>

<html>
<body>
<h2>❓ <code inline="">tblQuiz</code></h2>

Column | Type | Description
-- | -- | --
id | int | Primary key for the quiz
name | varchar(256) | Title of the quiz
topic_id | int | Foreign key to tblTopics.id
void | boolean | If true, quiz is inactive/voided
duration | int | Duration of the quiz in seconds
total_questions | int | Number of questions in the quiz
created_at | timestamp | Timestamp when the quiz was created
updated_at | timestamp | Timestamp when the quiz was last updated
created_by | int | Foreign key to tblUsers.id (creator)
updated_by | int | Foreign key to tblUsers.id (last editor)


<h3>🔗 Relationships</h3>
<ul>
<li>
<p><code inline="">topic_id</code> → <code inline="">tblTopics.id</code></p>
</li>
<li>
<p><code inline="">created_by</code> and <code inline="">updated_by</code> → <code inline="">tblUsers.id</code></p>
</li>
<li>
<p>Referenced by <code inline="">tblSubmissions.quiz_id</code></p>
</li>
</ul>
<h3>📝 Notes</h3>
<ul>
<li>
<p><code inline="">void = true</code> marks the quiz as logically deleted or disabled.</p>
</li>
<li>
<p><code inline="">duration</code> is measured in <strong>seconds</strong>, not minutes.</p>
</li>
</ul>
</body>
</html>

<html>
<body>
<h2>❔ <code inline="">tblQuestions</code></h2>

Column | Type | Description
-- | -- | --
id | int | Primary key. Unique ID for each question.
title | varchar(512) | The question content/text.
level | tinyint | Difficulty level (e.g., 1 = Easy, 3 = Hard).
marks | int | Marks assigned for the correct answer.
answer_id | int | FK to tblOptions.id; identifies the correct option.
topic_id | int | FK to tblTopics.id; associates question with a topic.
created_at | timestamp | When the question was created.
updated_at | timestamp | When the question was last modified.
created_by | int | FK to tblUsers.id; user who created it.
updated_by | int | FK to tblUsers.id; user who last updated it.


<h3>🔗 Relationships</h3>
<ul>
<li>
<p>Linked to <code inline="">tblTopics</code> by <code inline="">topic_id</code></p>
</li>
<li>
<p>Linked to <code inline="">tblOptions</code> for answer referencing (<code inline="">answer_id</code>)</p>
</li>
<li>
<p><code inline="">created_by</code> / <code inline="">updated_by</code> point to users in <code inline="">tblUsers</code></p>
</li>
</ul>
<h3>📝 Notes</h3>
<ul>
<li>
<p>A question can have multiple options (via <code inline="">tblOptions</code>)</p>
</li>
<li>
<p><code inline="">answer_id</code> must reference one of its own options</p>
</li>
<li>
<p>Used in quizzes through manual or random assignment in logic/scripts</p>
</li>
</ul>
</body>
</html>

<html>
<body>
<h2>📤 <code inline="">tblSubmissions</code></h2>

Column | Type | Description
-- | -- | --
id | int | Primary key. Unique identifier for each quiz submission.
user_id | int | Foreign key to tblUsers.id; the user who took the quiz.
quiz_id | int | Foreign key to tblQuiz.id; the quiz that was attempted.
attempt | int | Indicates which attempt number this is for the user-quiz pair.
configuration | JSON | Stores quiz-level settings (e.g., randomization, selected questions).
response | JSON | Contains user answers as key-value pairs (question ID → selected option).
started_at | timestamp | When the user began the quiz.
submitted_at | timestamp | When the user submitted the quiz.
updated_at | timestamp | Last modification time of the submission record.
status | tinyint | Submission status (e.g., 0 = pending, 1 = completed).
score | int | Score obtained by the user in this submission.
total_marks | int | Total possible marks for the quiz at the time of submission.


<h3>🔗 Relationships</h3>
<ul>
<li>
<p><code inline="">user_id</code> → <code inline="">tblUsers.id</code></p>
</li>
<li>
<p><code inline="">quiz_id</code> → <code inline="">tblQuiz.id</code></p>
</li>
</ul>
<h3>📝 Notes</h3>
<ul>
<li>
<p>Both <code inline="">configuration</code> and <code inline="">response</code> are stored in JSON format to allow flexible question/answer structures.</p>
</li>
<li>
<p>Multiple submissions may exist per user per quiz, distinguished by the <code inline="">attempt</code> number.</p>
</li>
<li>
<p>Useful for performance tracking, analytics, and audit purposes.</p>
</li>
</ul>
</body>
</html>

<html>
<body>
<h2>🐞 <code inline="">tblErrorLogs</code></h2>

Column | Type | Description
-- | -- | --
id | int | Primary key (unique error log ID)
procedure_name | varchar(256) | Name of the stored procedure where error occurred
params | text | Parameters passed to the procedure
error_code | int | MySQL error code
sqlstate_code | char(5) | SQLSTATE error classification
occured_at | timestamp | Time when the error was logged
message | text | Detailed error message


<h3>🔍 Purpose:</h3>
<p>Used for <strong>diagnosing issues in stored procedures</strong>, especially useful in production environments where silent failures must be traced via logs.</p>
</body>
</html>