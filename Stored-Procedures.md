<html>
<body>
<p>This document lists all the stored procedures used in the <code inline="">Quizzy.Database</code> project with detailed parameter definitions and their usage.</p>

<h2>🔧 Stored Procedure: <code inline="">usp_create_quiz</code></h2>
<p>Creates a new quiz and inserts it into the <code inline="">tblQuiz</code> table with the provided metadata.</p>
<h3>✅ Syntax</h3>
<pre><code class="language-sql">CALL usp_create_quiz(
    IN p_name VARCHAR(256),
    IN p_topic_id INT,
    IN p_duration INT,
    IN p_created_by INT,
    IN p_total_questions INT
);
</code></pre>
<h3>📥 Parameters</h3>

Mode | Name | Type | Description
-- | -- | -- | --
IN | p_name | VARCHAR(256) | Title of the quiz
IN | p_topic_id | INT | ID of the topic under which quiz is created
IN | p_duration | INT | Duration of quiz in seconds
IN | p_created_by | INT | User ID who creates the quiz
IN | p_total_questions | INT | Total number of questions in the quiz

<h3>📌 Description</h3>
<p>This procedure:</p>
<ul>
<li>
<p>Validates input fields.</p>
</li>
<li>
<p>Inserts a new record into <code inline="">tblQuiz</code>.</p>
</li>
<li>
<p>Logs any errors encountered during execution to <code inline="">tblErrorLog</code> using <code inline="">usp_log_error</code>.</p>
</li>
</ul>
<h3>💡 Example Usage</h3>
<pre><code class="language-sql">CALL usp_create_quiz(
    'Basics of SQL',
    2,          -- topic_id
    900,        -- 15 mins
    1,          -- created_by (user_id)
    10          -- total_questions
);
</code></pre>
<h3>⚠️ Notes</h3>
<ul>
<li>
<p>Ensure <code inline="">p_topic_id</code> exists in <code inline="">tblTopic</code>.</p>
</li>
<li>
<p><code inline="">p_created_by</code> must be a valid user ID.</p>
</li>
<li>
<p>Recommended <code inline="">p_total_questions</code>: 5 or 10 (as per application rule).</p>
</li>
<li>
<p><code inline="">p_duration</code> should be a positive integer.</p>
</li>
</ul>

<h2>🔧 Stored Procedure: <code inline="">usp_create_question</code></h2>
<p>Adds a new multiple-choice question under a specified topic, along with its options and correct answer.</p>
<h3>✅ Syntax</h3>
<pre><code class="language-sql">CALL usp_create_question(
    IN p_title VARCHAR(512),
    IN p_level TINYINT,
    IN p_marks INT,
    IN p_topic_id INT,
    IN p_option1 VARCHAR(512),
    IN p_option2 VARCHAR(512),
    IN p_option3 VARCHAR(512),
    IN p_option4 VARCHAR(512),
    IN p_correct_option TINYINT,
    IN p_created_by INT
);
</code></pre>
<h3>📥 Parameters</h3>

Mode | Name | Type | Description
-- | -- | -- | --
IN | p_title | VARCHAR(512) | Question text
IN | p_level | TINYINT | Difficulty level (e.g., 1 = Easy, 2 = Medium)
IN | p_marks | INT | Marks assigned for correct answer
IN | p_topic_id | INT | ID of the topic this question belongs to
IN | p_option1 | VARCHAR(512) | First answer option
IN | p_option2 | VARCHAR(512) | Second answer option
IN | p_option3 | VARCHAR(512) | Third answer option
IN | p_option4 | VARCHAR(512) | Fourth answer option
IN | p_correct_option | TINYINT | Correct option number (1 to 4)
IN | p_created_by | INT | ID of the user creating the question

<h3>📌 Description</h3>
<p>This procedure:</p>
<ul>
<li>
<p>Inserts a new question into the <code inline="">tblQuestion</code> table.</p>
</li>
<li>
<p>Validates all inputs before insertion.</p>
</li>
<li>
<p>Automatically handles question creation metadata.</p>
</li>
<li>
<p>Errors during execution are logged using <code inline="">usp_log_error</code>.</p>
</li>
</ul>
<h3>💡 Example Usage</h3>
<pre><code class="language-sql">CALL usp_create_question(
    'What does SQL stand for?',
    1,
    5,
    2, -- topic_id
    'Structured Query Language',
    'Simple Quick Language',
    'Statement Query Level',
    'None of the above',
    1, -- correct_option
    1  -- created_by
);
</code></pre>
<h3>⚠️ Notes</h3>
<ul>
<li>
<p><code inline="">p_correct_option</code> must be an integer between <strong>1</strong> and <strong>4</strong>.</p>
</li>
<li>
<p><code inline="">p_topic_id</code> must reference an existing topic in <code inline="">tblTopic</code>.</p>
</li>
<li>
<p>Text for all options should be meaningful and non-null.</p>
</li>
<li>
<p><code inline="">p_created_by</code> should be a valid user ID.</p>
</li>
</ul>

<h2>🔧 Stored Procedure: <code inline="">usp_create_topic</code></h2>
<p>Creates a new quiz topic and returns the generated topic ID.</p>
<h3>✅ Syntax</h3>
<pre><code class="language-sql">CALL usp_create_topic(
    IN p_name VARCHAR(512),
    IN p_created_by INT,
    OUT p_topic_id INT
);
</code></pre>
<h3>📥 Parameters</h3>

Mode | Name | Type | Description
-- | -- | -- | --
IN | p_name | VARCHAR(512) | Name of the new topic
IN | p_created_by | INT | ID of the user creating the topic
OUT | p_topic_id | INT | Output parameter to return the new topic ID

<h3>📌 Description</h3>
<p>This procedure:</p>
<ul>
<li>
<p>Inserts a new record into the <code inline="">tblTopic</code> table.</p>
</li>
<li>
<p>Ensures the topic name is stored along with the creator’s ID and timestamp.</p>
</li>
<li>
<p>Sets the <code inline="">p_topic_id</code> output variable with the newly created ID.</p>
</li>
<li>
<p>Any errors during execution are logged using <code inline="">usp_log_error</code>.</p>
</li>
</ul>
<h3>💡 Example Usage</h3>
<pre><code class="language-sql">-- Declare a variable to hold the returned ID
SET @topic_id = 0;

-- Call the procedure
CALL usp_create_topic('Database Fundamentals', 1, @topic_id);

-- View the new topic ID
SELECT @topic_id;
</code></pre>
<h3>⚠️ Notes</h3>
<ul>
<li>
<p><code inline="">p_name</code> should be unique or meaningful for users.</p>
</li>
<li>
<p><code inline="">p_created_by</code> must be a valid user ID.</p>
</li>
<li>
<p>You must define and use a session variable (like <code inline="">@topic_id</code>) to capture the OUT value.</p>
</li>
</ul>

<h2>🔧 Stored Procedure: <code inline="">usp_delete_quiz</code></h2>
<p>Marks a quiz as deleted by updating its status and audit fields.</p>
<h3>✅ Syntax</h3>
<pre><code class="language-sql">CALL usp_delete_quiz(
    IN p_quiz_id INT,
    IN p_deleted_by INT
);
</code></pre>
<h3>📥 Parameters</h3>

Mode | Name | Type | Description
-- | -- | -- | --
IN | p_quiz_id | INT | ID of the quiz to be deleted
IN | p_deleted_by | INT | ID of the user performing the deletion

<h3>📌 Description</h3>
<p>This procedure:</p>
<ul>
<li>
<p>Soft-deletes a quiz by updating its <code inline="">is_deleted</code> or similar flag in the <code inline="">tblQuiz</code> table.</p>
</li>
<li>
<p>Records who deleted the quiz and when (via <code inline="">deleted_by</code> and <code inline="">deleted_at</code> fields).</p>
</li>
<li>
<p>Validates whether the quiz exists before deletion.</p>
</li>
<li>
<p>Logs errors using <code inline="">usp_log_error</code> if anything goes wrong.</p>
</li>
</ul>
<h3>💡 Example Usage</h3>
<pre><code class="language-sql">CALL usp_delete_quiz(5, 1); -- Delete quiz with ID 5 by user ID 1
</code></pre>
<h3>⚠️ Notes</h3>
<ul>
<li>
<p>This is typically a <strong>soft delete</strong> — the quiz is marked as deleted, not removed from the database.</p>
</li>
<li>
<p><code inline="">p_deleted_by</code> must be a valid user.</p>
</li>
<li>
<p>Make sure front-end and reporting tools exclude soft-deleted quizzes.</p>
</li>
</ul>

<h2>🔧 Stored Procedure: <code inline="">usp_get_leaderboard</code></h2>
<p>Fetches the leaderboard for a specific quiz, showing top scorers in descending order.</p>
<h3>✅ Syntax</h3>
<pre><code class="language-sql">CALL usp_get_leaderboard(
    IN p_quiz_id INT
);
</code></pre>
<h3>📥 Parameters</h3>

Mode | Name | Type | Description
-- | -- | -- | --
IN | p_quiz_id | INT | ID of the quiz to get leaderboard for

<h3>⚠️ Notes</h3>
<ul>
<li>
<p><code inline="">p_quiz_id</code> must reference an existing quiz in <code inline="">tblQuiz</code>.</p>
</li>
<li>
<p>Tied scores are sorted by the earliest submission time.</p>
</li>
<li>
<p>Useful for frontend leaderboard components or competition ranking.</p>
</li>
</ul>

<h2>🔧 Stored Procedure: <code inline="">usp_get_questions</code></h2>
<p>Retrieves the details of multiple questions by their IDs.</p>
<h3>✅ Syntax</h3>
<pre><code class="language-sql">CALL usp_get_questions(
    IN p_ids VARCHAR(1024)
);
</code></pre>
<h3>📥 Parameters</h3>

Mode | Name | Type | Description
-- | -- | -- | --
IN | p_ids | VARCHAR(1024) | Comma-separated list of question IDs

<h3>⚠️ Notes</h3>
<ul>
<li>
<p><code inline="">p_ids</code> must contain valid numeric IDs separated by commas (<code inline="">e.g., '2,3,4'</code>).</p>
</li>
<li>
<p>Empty or invalid IDs may result in an empty result set.</p>
</li>
<li>
<p>This is typically used internally during quiz start or quiz submission.</p>
</li>
</ul>

<h2>🔧 Stored Procedure: <code inline="">usp_get_quizzes</code></h2>
<p>Fetches the list of quizzes under a specified topic.</p>
<h3>✅ Syntax</h3>
<pre><code class="language-sql">CALL usp_get_quizzes(
    IN p_topic_id INT
);
</code></pre>
<h3>📥 Parameters</h3>

Mode | Name | Type | Description
-- | -- | -- | --
IN | p_topic_id | INT | ID of the topic to filter quizzes

<h3>⚠️ Notes</h3>
<ul>
<li>
<p><code inline="">p_topic_id</code> must exist in the <code inline="">tblTopic</code> table.</p>
</li>
<li>
<p>Only active quizzes (not deleted or expired) are typically returned.</p>
</li>
<li>
<p>Useful in topic-wise quiz navigation UIs or dropdowns.</p>
</li>
</ul>

<h2>🔧 Stored Procedure: <code inline="">usp_get_topics</code></h2>
<p>Retrieves the list of all available quiz topics.</p>
<h3>✅ Syntax</h3>
<pre><code class="language-sql">CALL usp_get_topics();
</code></pre>
<h3>📥 Parameters</h3>
<blockquote>
<p>This procedure does <strong>not</strong> require any input parameters.</p>
</blockquote>
<h3>📌 Description</h3>
<p>This procedure:</p>
<ul>
<li>
<p>Fetches all active topics from the <code inline="">tblTopic</code> table.</p>
</li>
<li>
<p>Typically used to populate topic dropdowns, filters, or navigation menus.</p>
</li>
<li>
<p>Returns each topic’s ID, name, creator, and timestamps.</p>
</li>
</ul>
<h3>💡 Example Usage</h3>
<pre><code class="language-sql">CALL usp_get_topics(); -- Get list of all quiz topics
</code></pre>
<h3>🖥️ Sample Output (Expected Columns)</h3>

topic_id | name | created_by | created_at
-- | -- | -- | --
1 | Databases | 1 | 2025-07-20 09:00:00
2 | Java Programming | 2 | 2025-07-21 11:30:00

<h3>⚠️ Notes</h3>
<ul>
<li>
<p>Usually excludes soft-deleted topics, if applicable.</p>
</li>
<li>
<p>Ideal for UI components such as:</p>
<ul>
<li>
<p>Quiz creation forms</p>
</li>
<li>
<p>Quiz filters by topic</p>
</li>
<li>
<p>Analytics per topic</p>
</li>
</ul>
</li>
</ul>

<h2>🔧 Stored Procedure: <code inline="">usp_get_user</code></h2>
<p>Fetches the profile details of a specific user by their ID.</p>
<h3>✅ Syntax</h3>
<pre><code class="language-sql">CALL usp_get_user(
    IN p_user_id INT
);
</code></pre>
<h3>📥 Parameters</h3>

Mode | Name | Type | Description
-- | -- | -- | --
IN | p_user_id | INT | ID of the user to retrieve

<h3>⚠️ Notes</h3>
<ul>
<li>
<p><code inline="">p_user_id</code> must refer to an existing user in <code inline="">tblUser</code>.</p>
</li>
<li>
<p>Sensitive information like password hashes is <strong>not</strong> returned.</p>
</li>
<li>
<p>Useful for:</p>
<ul>
<li>
<p>Displaying user profile data</p>
</li>
<li>
<p>Admin viewing/editing user accounts</p>
</li>
</ul>
</li>
</ul>

<h2>🔧 Stored Procedure: <code inline="">usp_log_error</code></h2>
<p>Logs an error event into the error tracking table for debugging and audit purposes.</p>
<h3>✅ Syntax</h3>
<pre><code class="language-sql">CALL usp_log_error(
    IN p_error_code INT,
    IN p_error_message VARCHAR(255),
    IN p_context VARCHAR(255)
);
</code></pre>
<h3>📥 Parameters</h3>

Mode | Name | Type | Description
-- | -- | -- | --
IN | p_error_code | INT | Numeric code representing the type of error
IN | p_error_message | VARCHAR(255) | Error message or exception text
IN | p_context | VARCHAR(255) | Context or source of the error (e.g., procedure name, operation)

<h3>⚠️ Notes</h3>
<ul>
<li>
<p>Ensure the <code inline="">tblErrorLog</code> table exists and has the necessary columns (<code inline="">error_code</code>, <code inline="">error_message</code>, <code inline="">context</code>, <code inline="">logged_at</code>).</p>
</li>
<li>
<p>This should be called from inside <code inline="">CATCH</code> blocks or <code inline="">DECLARE HANDLER</code> sections in other procedures.</p>
</li>
</ul>

<h2>🔧 Stored Procedure: <code inline="">usp_register_user</code></h2>
<p>Registers a new user into the system by inserting their basic details into the user table.</p>
<h3>✅ Syntax</h3>
<pre><code class="language-sql">CALL usp_register_user(
    IN p_full_name VARCHAR(100),
    IN p_email VARCHAR(100),
    IN p_password VARCHAR(255)
);
</code></pre>
<h3>📥 Parameters</h3>

Mode | Name | Type | Description
-- | -- | -- | --
IN | p_full_name | VARCHAR(100) | Full name of the user
IN | p_email | VARCHAR(100) | Email address (must be unique)
IN | p_password | VARCHAR(255) | Hashed password for secure storage

<h3>⚠️ Notes</h3>
<ul>
<li>
<p>Duplicate email addresses may result in an error unless handled gracefully.</p>
</li>
<li>
<p>You can pair this procedure with <code inline="">usp_log_error</code> for robust error tracking.</p>
</li>
<li>
<p>Consider validating email format and password strength before calling this SP.</p>
</li>
</ul>

</body>
</html>