# Automated Logic Puzzle ETL Pipeline

A serverless data engineering pipeline that uses Generative AI to create unique, educational logic puzzles. The system operates on a stateful architecture, ensuring no content is ever repeated by maintaining a persistent history log in a PostgreSQL database.

## 🏗 System Architecture
**Tech Stack:** n8n, PostgreSQL (Supabase), Google Gemini 2.5 pro, Telegram Bot API, JavaScript.

![Workflow Architecture](architecture.png)

## Workflow Node Breakdown

The pipeline follows a linear **ETL (Extract, Transform, Load)** pattern enforced by the following nodes:

### 1. Schedule Trigger (The Orchestrator)
* **Role:** CRON Job / Trigger.
* **Function:** Initiates the workflow execution cycle automatically every 4 hours. It ensures high availability and consistent delivery without manual intervention.

### 2. PostgreSQL: Read History (Extraction)
* **Role:** Data Extraction & State Retrieval.
* **Function:** Connects to the remote Supabase instance and executes a `SELECT` query to retrieve the `question_text` of all previously asked puzzles.
* **Purpose:** This step provides the "Memory" for the AI, enabling a Retrieval-Augmented Generation (RAG) pattern where past data informs future generation.

### 3. Code: History Formatting (Transformation)
* **Role:** Data Transformation.
* **Function:** Uses JavaScript (`.map()` and `.join()`) to flatten the JSON array returned by the database into a single, newline-separated string.
* **Purpose:** Prepares the data for injection into the LLM prompt as a "Negative Constraint" context window.

### 4. Google Gemini Chat Model (Generation)
* **Role:** Content Generation (LLM).
* **Function:** Generates the logic puzzle based on a strictly engineered prompt.
* **Logic:**
    * **Context Awareness:** Receives the history string to avoid duplicates.
    * **Language Control:** Enforces CEFR Level B1 (Simple English) for accessibility.
    * **Formatting:** Outputs specific `||spoiler||` tags for the answer key.

### 5. Code: Payload Sanitization (Transformation)
* **Role:** Data Cleaning & Error Handling.
* **Function:** A critical middleware layer that parses the raw AI response. It uses **Regex** to escape special characters (like `.` `-` `!`) required by Telegram's strict MarkdownV2 parser.
* **Purpose:** Prevents API `400 Bad Request` errors caused by unescaped characters, ensuring 99.9% delivery success.

### 6. Telegram Bot (Delivery)
* **Role:** Content Delivery.
* **Function:** Dispatches the sanitized, formatted payload to the end-user via the Telegram Bot API. Renders the answer with interactive spoiler masking.

### 7. PostgreSQL: Write State (Loading)
* **Role:** Data Persistence.
* **Function:** Executes an `INSERT` operation to commit the newly generated question into the database.
* **Purpose:** Updates the system state. By saving the question immediately after sending, the system ensures this specific puzzle is excluded from the *next* execution cycle.

## 🛠 Setup & Installation

1.  **Database Setup:**
    Run the `database_schema.sql` script (included in this repo) on your PostgreSQL instance to create the `puzzle_history` table.
2.  **Import Workflow:**
    Import `workflow.json` into your n8n editor.
3.  **Environment Variables:**
    Configure the following credentials in n8n:
    * `SUPABASE_CREDENTIALS` (Host, User, Password, Database)
    * `GOOGLE_GEMINI_API_KEY`
    * `TELEGRAM_BOT_TOKEN`

---

<small> This project and its materials were used to prepare for an IQ interview. They are provided for educational and demonstrational purposes only. </small>

