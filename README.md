# elip-mcp

A local Model Context Protocol (MCP) server built with FastMCP, SQLite, NumPy, Google GenAI embeddings, and pytest. It gives MCP-compatible AI assistants persistent candidate memory, strict SQL-level dealbreaker filtering, semantic internship matching, skill-gap breakdowns, and a ready-to-use resume-audit prompt.

## Why I Built This (and What It Does)
Repeating your skills, remote preferences, and minimum stipend every time you open a new chat gets old fast. `elip-mcp` saves your candidate profile locally and enforces your non-negotiables automatically:

- **Persistent Candidate Memory (`memory.py` + `elip_mcp.db`):** Keeps your `skills`, `target_roles`, `min_stipend`, `require_remote` flag, and `dealbreakers` stored in SQLite (`candidate_profile`) right alongside the internship listings (`jobs`).
- **Hard Dealbreaker Filtering + Semantic Ranking (`server.py`):** Uses SQLite to immediately filter out roles that don't meet your minimum stipend or remote work requirements (`work_mode`). From there, it scores the remaining roles using `gemini-embedding-001` and `NumPy` cosine similarity, returning a `semantic_score`, `why_it_fits`, and `skill_gaps`.
- **MCP Primitives (`server.py`):**
  - **Resource (`career://profile/current`):** Pulls your current candidate profile and constraints.
  - **Tool (`update_career_memory`):** Updates and saves your preferences and dealbreakers on the fly.
  - **Tool (`match_internships`):** Filters and ranks internships based on your search query and saved profile.
  - **Prompt (`audit_resume_for_job`):** Guides your AI assistant to compare your profile against a specific `job_id`, then generate fit notes, highlight skill gaps, and draft 3 tailored resume bullets.

Note: Right now, this runs against seeded sample internship listings in `elip_mcp.db` rather than live scraped job boards.

## Project Structure
- `memory.py`: Handles the SQLite connection and schema (`get_conn`, `init_db`), Gemini embedding generation (`embed_text`), and `cosine_similarity` math.
- `seed_jobs.py`: Populates `elip_mcp.db` with sample internship listings for testing.
- `server.py`: The main FastMCP server (`Elip Career MCP Server`) that wires up the resource, tools, and prompt.
- `test_evals.py`: A `pytest` suite that verifies dealbreaker logic, output structure, and edge cases.

## Getting Started

Run these commands from `C:\Users\Gokul\Documents\Goku\elip-mcp` inside your virtual environment:

### 1. Set up your `.env` file
Create a `.env` file in the project root and drop in your Gemini API key:

```env
GEMINI_API_KEY=your_api_key_here
