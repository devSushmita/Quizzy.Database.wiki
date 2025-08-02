## 🧠 Design Decisions

**Key architectural choices and performance considerations**


### ⚙️ 1. **Modular Database Structure**

* **Why:** Easier to maintain, scale, and test independently.
* **How:**

  * Each core entity (e.g., Quiz, Question, User) is represented by its own table.
  * Foreign keys enforce relationships, promoting referential integrity.


### 📊 2. **Normalized Schema**

* **Why:** Avoid data redundancy and improve consistency.
* **How:**

  * Quiz and Questions split into `tblQuiz` and `tblQuestions`.
  * Topics are stored in a separate `tblTopics` table and linked via `topic_id`.


### 🧩 3. **Use of Stored Procedures**

* **Why:** Encapsulate business logic in the DB layer for reusability and performance.
* **Examples:**

  * `usp_create_quiz`, `usp_get_history`, `usp_log_error`.
* **Benefits:** Easier maintenance, parameterized queries, better performance under load.


### 🚦 4. **Quiz Lifecycle with Status Codes**

* **Why:** Efficient state management of a quiz.
* **How:**

  * `status` field in `tblQuiz` and `tblSubmissions`:

    * `1`: In Progress
    * `2`: Completed
    * `4`: Expired (Timed out)


### 🗃️ 5. **Indexing for Fast Querying**

* **Why:** Improve performance for reads on large tables.
* **How:**

  * Indexes on `email` in `tblUsers`, `quiz_id` in `tblQuestions`, `user_id` in `tblSubmissions`, etc.


### ⏱️ 6. **Auto Submission via Events**

* **Why:** Automatically expire or submit pending quizzes.
* **How:**

  * `ev_auto_timeout_submissions` runs every 2 minutes and updates timed-out entries.


### 🛡️ 7. **Error Logging Table**

* **Why:** Capture backend/application issues for debugging and audit.
* **How:**

  * `tblErrorLogs` records error message, user, and timestamp.
  * Populated via `usp_log_error`.


### 🔐 8. **Minimal Data Exposure**

* **Why:** Security and performance.
* **How:**

  * Stored procedures abstract raw queries.
  * No direct table access for frontend apps.


### 📦 9. **Seed Scripts for Testability**

* **Why:** Fast environment setup for development and CI/CD.
* **How:**

  * Located in `/db/seeds/` folder, one per table (e.g., `tblQuiz.seeds.sql`).


### 🧪 10. **Lightweight Quiz Engine**

* **Why:** Keep logic database-centric to avoid app-side complexity.
* **How:**

  * Timer, status transitions, and scoring handled in procedures and events.
