# AI customer support

An email support bot for Harbor & Pine, a store that sells inflatable paddle boards and flat-pack shelving on Amazon. It reads new emails in a Gmail inbox, answers what it can from a knowledge base, and hands everything else to a person.

## How it works

1. `app/poller.py` checks the inbox every `POLL_INTERVAL_SECONDS` for mail without the `ai-processed` label.
2. `app/guards.py` skips mail the bot must not answer: its own messages, auto-replies, and bulk or list mail.
3. `app/ai/classifier.py` (a small model) picks a knowledge base section and flags emails that need a person, such as refunds, anger, order status, or instructions aimed at the bot.
4. `app/ai/agent.py` (a larger model) reads the knowledge base through two tools, `list_sections` and `get_section`, and drafts the reply. It also reports any product problem it found.
5. `app/ai/decide.py` and `app/ai/rules.py` make the final call in plain Python. The models propose; the code decides. The bot replies only when every check passes. Otherwise it sends a short acknowledgement and adds the `needs-human` label.
6. `app/db.py` stores events, tickets and messages in Postgres (Supabase). The poller skips a thread that has the `needs-human` label.

## Project layout

| Path | Purpose |
|---|---|
| `app/` | Poller, Gmail client, pipeline, database helpers, FastAPI app (`/health` only for now) |
| `app/ai/` | Classifier, support agent, decision rules, schemas |
| `knowledge_base/` | One Markdown file per section; each `##` heading is one entry |
| `scripts/` | Gmail token helper and connection check, knowledge base seed script |
| `supabase/` | Supabase config and the schema migration |
| `evals/` | Golden emails and the eval runner |

## Setup

You need Python 3.13, [uv](https://docs.astral.sh/uv/), a Supabase project, a Google Cloud OAuth client with the Gmail API enabled, and an Anthropic API key.

1. Install dependencies:

   ```bash
   uv sync
   ```

2. Copy the example environment file and fill it in:

   ```bash
   cp .env.example .env
   ```

   | Variable | Meaning |
   |---|---|
   | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REFRESH_TOKEN` | Gmail access (see step 3) |
   | `DATABASE_URL` | Postgres connection string of your Supabase project |
   | `ANTHROPIC_API_KEY` | Key for the models |
   | `CLASSIFIER_MODEL`, `AGENT_MODEL` | Models as `provider:name`; defaults are in `app/config.py` |
   | `POLL_INTERVAL_SECONDS` | Seconds between inbox checks |
   | `DASHBOARD_USERNAME`, `DASHBOARD_PASSWORD` | Reserved for the dashboard, which is not built yet |

3. Get a Gmail refresh token. Download your OAuth client file as `credentials.json` in the project root, then run the script and copy the three values it prints into `.env`:

   ```bash
   uv run python -m scripts.get_refresh_token
   ```

   `.env` and `credentials.json` are gitignored. Keep it that way.

4. Create the tables by applying `supabase/migrations/` to your Supabase project, for example with the Supabase CLI (`supabase db push` on a linked project).

5. Load the knowledge base into the database:

   ```bash
   uv run python -m scripts.seed_knowledge_base
   ```

   The script upserts one row per entry and prints the count for each file. Run it again after editing the Markdown files. It overwrites the stored text of every entry, so changes made in the database by hand are lost.

## Run

Start the poller:

```bash
uv run python -m app.poller
```

The bot sends real replies from the connected Gmail account. Use a test inbox while you are trying it out. `scripts/gmail_check.py` also sends a reply, to the newest message in the inbox.

Start the API:

```bash
uv run fastapi dev app/main.py
```

## Evals

The evals run the full pipeline over the emails in `evals/golden_emails.py` and check two things for each: the section and the action (reply or escalate). They call the model API and read the knowledge base from the database, so seed it first.

```bash
uv run python -m evals.run_evals
```

Model output varies a little between runs, so run the evals more than once after a change. They do not check the wording of the replies.

## Changing behaviour

- **Facts and tone:** edit `knowledge_base/*.md`, then seed again.
- **Which section an email goes to, and when to escalate:** edit the instructions in `app/ai/classifier.py`.
- **How a product problem is handled (valve check, new board, panels):** edit `app/ai/rules.py`.
- **A different model provider:** change `CLASSIFIER_MODEL` and `AGENT_MODEL`, set that provider's API key, and install its extra in `pyproject.toml`. Model calls go through Pydantic AI; the code is not tied to one provider.

## Notes

- The model clients keep connections open on one event loop. `decide()` is for single-threaded callers such as the poller. Anything that runs several emails at once should use `decide_async()` on a single event loop, as the evals do.
