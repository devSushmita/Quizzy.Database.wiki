<html>
<body>
<h3>🔹 <code inline="">ufn_is_admin(p_user_id INT)</code></h3>
<p>Checks if the given user is an <strong>administrator</strong>.</p>

Property | Value
-- | --
Type | Scalar Function
Returns | BOOLEAN
Deterministic | Yes
Reads SQL Data | Yes


<h4>🔄 Logic</h4>
<ul>
<li>
<p>Looks up <code inline="">tblUsers</code> to find if the user’s <code inline="">role_id = 1</code> (Admin role).</p>
</li>
<li>
<p>Returns <code inline="">TRUE</code> if the user is an admin, else <code inline="">FALSE</code>.</p>
</li>
</ul>
<h4>📌 Usage</h4>
<pre><code class="language-sql">SELECT ufn_is_admin(101);  -- Returns TRUE or FALSE
</code></pre>
</body>
</html>

<html>
<body>
<h3>⏰ <code inline="">ev_auto_timeout_submissions</code></h3>
<p>Automatically <strong>expires quiz submissions</strong> that have exceeded the allotted time.</p>

Property | Value
-- | --
Type | MySQL Scheduled Event
Runs Every | 2 minutes
Starts | Immediately on creation
Preserve | Yes (event remains after execution)
Status | Enabled


<h4>📌 Query Snippet</h4>
<pre><code class="language-sql">UPDATE tblSubmissions AS s
INNER JOIN tblQuiz AS q ON q.id = s.quiz_id
SET
    s.status = 4,
    s.updated_at = UTC_TIMESTAMP()
WHERE
    s.status = 1
    AND s.started_at IS NOT NULL
    AND q.duration &gt; 0
    AND s.started_at + INTERVAL q.duration SECOND &lt;= UTC_TIMESTAMP();
</code></pre>
<blockquote>
</blockquote>
</body>
</html>