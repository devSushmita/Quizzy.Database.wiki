<html>
<body>
<h1>🗂️ Database Schema</h1>
<p>This page gives an overview of the database structure and relationships used in the <strong>Quizzy</strong> system.</p>
<h2>📘 Schema Overview</h2>
<p>The schema is designed to handle:</p>
<ul>
<li>
<p>User management with roles</p>
</li>
<li>
<p>Topic-based quiz creation</p>
</li>
<li>
<p>Question and option handling</p>
</li>
<li>
<p>Quiz submissions and scoring</p>
</li>
<li>
<p>Logging errors from procedures</p>
</li>
</ul>
<h2>🧩 Entity Overview</h2>

Table | Purpose
-- | --
tblUsers | Stores user accounts and roles
tblRoles | Defines user roles (e.g., Admin, Student)
tblTopics | Represents quiz topics
tblQuiz | Defines quizzes under a topic
tblQuestions | Stores quiz questions under topics
tblOptions | Options for each question
tblSubmissions | Tracks quiz attempts, answers, and scores
tblErrorLogs | Logs database/procedure errors for auditing


<h2>🔗 Key Relationships</h2>
<ul>
<li>
<p><strong>Users &amp; Roles</strong></p>
<ul>
<li>
<p><code inline="">tblUsers.role_id → tblRoles.id</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Quizzes</strong></p>
<ul>
<li>
<p>Belong to a <code inline="">topic_id → tblTopics.id</code></p>
</li>
<li>
<p>Created/updated by <code inline="">tblUsers</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Questions</strong></p>
<ul>
<li>
<p>Belong to a <code inline="">topic_id</code></p>
</li>
<li>
<p>Have an <code inline="">answer_id</code> (points to correct option)</p>
</li>
<li>
<p>Created by users</p>
</li>
</ul>
</li>
<li>
<p><strong>Options</strong></p>
<ul>
<li>
<p>Linked to <code inline="">question_id → tblQuestions.id</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Submissions</strong></p>
<ul>
<li>
<p>Links users (<code inline="">user_id</code>) and quizzes (<code inline="">quiz_id</code>)</p>
</li>
<li>
<p>Tracks attempts, responses (JSON), score, status</p>
</li>
</ul>
</li>
<li>
<p><strong>Error Logs</strong></p>
<ul>
<li>
<p>Track DB errors with context like <code inline="">procedure_name</code>, <code inline="">params</code>, and <code inline="">message</code></p>
</li>
</ul>
</li>
</ul>
<h2>🖼️ ER Diagram</h2>
<blockquote>
<p><img src="https://chatgpt.com/assets/Quizzy-ERD.jpeg" alt="Quizzy ER Diagram"><br>
<em>This diagram shows how entities relate to one another.</em><br>
<em>(You can replace this with the actual image file in your wiki repo.)</em></p>
</blockquote>
<h2>📎 Notes</h2>
<ul>
<li>
<p>All create/update metadata (<code inline="">created_by</code>, <code inline="">updated_by</code>, etc.) link back to <code inline="">tblUsers.id</code></p>
</li>
<li>
<p>Timestamps track changes for auditing and history</p>
</li>
<li>
<p>JSON fields in <code inline="">tblSubmissions</code> support flexible answer formats</p>
</li>
</ul>
</body>
</html>