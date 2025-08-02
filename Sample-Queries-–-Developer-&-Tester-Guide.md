### 🔍 1. View All Quizzes

```sql
SELECT * FROM tblQuiz ORDER BY created_at DESC;
```

### 🔍 2. View All Questions of a Quiz

```sql
SELECT q.*
FROM tblQuestions q
JOIN tblQuiz quiz ON quiz.id = q.quiz_id
WHERE quiz.id = 1;
```


### 🔍 3. View All Topics

```sql
SELECT * FROM tblTopics ORDER BY topic_name;
```


### 🔍 4. Get All Submissions of a User

```sql
SELECT *
FROM tblSubmissions
WHERE user_id = (SELECT id FROM tblUsers WHERE email = 'test@example.com');
```


### 🔍 5. Check Quiz Status (In Progress / Completed)

```sql
SELECT id, title, status
FROM tblQuiz
WHERE status IN (1, 2); -- 1: In Progress, 2: Completed
```


### 🔍 6. View Quiz History for a User

```sql
CALL usp_get_history('test@example.com');
```


### 🔍 7. View Leaderboard of a Quiz

```sql
CALL usp_get_leaderboard(1); -- 1 = quiz_id
```


### 🧪 8. Register Test User

```sql
CALL usp_register_user('test@example.com', 'Test User');
```


### 🛠️ 9. Log a Custom Error (for test/debugging)

```sql
CALL usp_log_error('Test Error: Something went wrong in the UI.', 'test@example.com');
```


### 🧹 10. Delete a Quiz (Cleans up related records too)

```sql
CALL usp_delete_quiz(1);
```

### ⏳ 11. See Timeouts (e.g., quizzes force-submitted)

```sql
SELECT *
FROM tblSubmissions
WHERE status = 4; -- 4: Expired/Timed Out
```