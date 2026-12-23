# twitter-bot

An AI news bot for X. It reads RSS feeds, groups repeat stories, scores them with an LLM and writes a short post about the ones that pass.

Dry run is on by default. In dry run the post is saved and logged, and nothing is sent to X.

## What it does

- Reads a list of 13 RSS feeds, including AI lab blogs, tech news sites, arXiv cs.AI and Hacker News. If a feed fails, the bot logs it and moves on.
- Groups articles about the same story, so one story gets one post.
- Gives each story a confidence score and an importance score.
- Asks three LLM reviewers with different interests to vote on the story.
- Writes a post of up to 280 characters. The prompt asks for a short opinion line, so a post is not a neutral summary.
- Limits how often it posts: 8 a day, at least 45 minutes apart. Breaking news ignores the daily limit but still waits 10 minutes after the last post.
- Saves the reason when a story is rejected.

## How it works

1. **Poll.** Fetch the feeds, drop articles older than 7 days and keep up to 10 of the newest from each feed. Turn each new article into an embedding, a list of numbers that stands for its meaning, with the `all-MiniLM-L6-v2` model.
2. **Group.** Compare embeddings with recent stories using pgvector. Close matches join the same story.
3. **Check sources.** A story passes if it has two or more articles, even from the same feed, or one article from an official source. A single article from any other source goes to the LLM for a check. The LLM sees the title, summary and link, but not the name of the source. It does not look the claim up elsewhere.
4. **Score.** The LLM rates importance from 0 to 1. The prompt tells it to score stories that are not about AI close to 0. Research papers need a higher score to pass.
5. **Vote.** Before a story is posted, three reviewer prompts (business, technical, culture) vote yes or no. When all three answer, a story needs two yes votes.
6. **Post.** The LLM writes the text. The bot then logs it in dry run, or sends it to X.

Celery runs steps 1 to 4 every 5 minutes. Every 45 minutes it runs steps 5 and 6 and posts at most one story. Breaking stories do not wait for that: they go to the vote right after scoring. Other stories are dropped if their newest article is more than 24 hours old. These times and the score limits are settings in `.env`.

## Tech

Python 3.11, FastAPI, Celery, Redis, Postgres with pgvector, SQLAlchemy, Alembic, sentence-transformers and Tweepy. The LLM can be Anthropic, OpenAI, Groq or Gemini.

## Run it

You need Docker and an API key for one LLM provider. The bot needs the key even to read the feeds.

```bash
git clone https://github.com/Darsh-8/twitter-bot.git
cd twitter-bot
cp .env.example .env
```

In `.env`, set `LLM_PROVIDER` and the matching key, for example `ANTHROPIC_API_KEY`. Leave `DRY_RUN=true`.

Start the API with its database, create the tables and load the feeds:

```bash
docker compose up -d --build postgres redis api
docker compose exec api alembic upgrade head
docker compose exec api python scripts/seed_sources.py
```

Run one full cycle by hand:

```bash
docker compose exec api python scripts/run_manual_cycle.py
```

The first run downloads the embedding model. Each cycle calls the LLM, so it can cost money or use up your provider's limit.

Start the worker and the schedule:

```bash
docker compose up -d
```

Two scripts show what the prompts produce, without posting. The first writes a post and the second runs the vote. If you change a prompt, run `docker compose up -d --build` first. The scripts use the oldest approved story, or any story you pick with `--story-id`:

```bash
docker compose exec api python scripts/preview_tweet.py
docker compose exec api python scripts/preview_council.py
```

The API docs are at `http://localhost:8000/docs`. The API has no login, so do not put it on the public internet.

To run scripts outside Docker, change the port in `DATABASE_URL` to 5433. That is the port Compose publishes for Postgres.

### Post for real

Add the four X keys to `.env` (`X_API_KEY`, `X_API_SECRET`, `X_ACCESS_TOKEN`, `X_ACCESS_TOKEN_SECRET`) and set `DRY_RUN=false`. Then run `docker compose up -d` again. The bot posts without asking a person first, so read its dry run posts before you do this.

## Tests

```bash
pip install -e ".[dev]"
pytest
```

The tests use fake feeds, a fake LLM and in-memory storage. They do not call any outside service.

## Project layout

```text
src/newsbot/domain        data models and statuses
src/newsbot/application   pipeline steps and interfaces
src/newsbot/adapters      LLM providers, database, RSS and X clients
src/newsbot/celery_app    scheduled tasks
src/newsbot/api           admin API
scripts                   feed loading, manual run and previews
```

## What is not done yet

- Links. A post does not link to its source.
- Threads. The LLM can suggest one, but the bot only writes single posts.
- Images. Posts are text only.
- Sources other than RSS.
- Login for the admin API.

## Known problems

- The API pages that list stories, tweets, rejections and votes return an error as soon as there is data to show.
- The end-to-end test fails. Its sample articles have a fixed date, and the bot now drops them for being older than 7 days.
- If X refuses a post and trying again will not help, the story is still marked as posted.
- A story that fails the source check is checked again every cycle for up to 48 hours. Each cycle checks the 20 oldest waiting stories, so a full queue delays newer ones.
