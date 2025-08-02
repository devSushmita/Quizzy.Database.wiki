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

</body>
</html>