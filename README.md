# Senty — Bias Analysis Platform

A conversational platform for analyzing bias in any casual written work — news articles, blogs, opinion pieces, social media posts, or public speeches. Built on the principle that truly neutral text requires no adjectives, since descriptive language is the primary vehicle through which bias enters writing.

## Inspiration

Our inspiration came from a simple experiment: we created two separate accounts on Instagram and TikTok and interacted exclusively with opposing sides of the political spectrum. The results were stark — each account became a bubble of homogeneous opinions, with content on either side mirroring the same magnitude of bias. Algorithm-driven platforms don't just reflect our views; they amplify and entrench them.

This confirmed that echo chambers aren't accidental — they're structural. We built Senty to give users a way to step outside that structure and see the text in front of them for what it actually is.

## What It Does

Senty offers a non-intimidating, accessible way for anyone to interrogate written content. Paste any text — an article, a speech, a tweet, a blog post — and Senty analyzes it across three dimensions:

- **Extremity** — how far the language deviates from neutral ground
- **Subjectivity** — the ratio of opinion to fact in the writing
- **Factual Accuracy** — how well claims hold up against known information

Each dimension is scored out of 10. The analysis fixates on adjective usage alongside broader linguistic patterns, since adjectives are the primary mechanism through which writers inject perspective into otherwise factual statements. Senty also surfaces key points and educational takeaways relevant to the content.

## How We Built It

- **Backend:** FastAPI with Pydantic validation for structured input handling
- **Analysis:** OpenAI's GPT-3.5 returns structured JSON including a summary, educational insights, and numerical ratings across all three dimensions
- **Scraping:** BeautifulSoup handles direct URL ingestion so users can submit links instead of raw text
- **Frontend:** React with a chat-based interface and SVG-based rating visualizations
- **Communication:** REST API endpoints bridging frontend and backend via the Requests library

## Challenges

The biggest technical hurdle was ensuring clean communication between frontend and backend — our first time working extensively with HTTP requests. We used Postman to test endpoints and simulate requests, which helped us pinpoint response format discrepancies early. On the analysis side, sourcing unbiased reference data and working within the recency limitations of generative AI APIs required careful scoping of what Senty claims to measure.

## What's Next

The most immediate priority is packaging Senty as a browser extension — running passively in the background as you browse, automatically analyzing the text on any page you visit and surfacing a small notification with the extremity, subjectivity, and accuracy scores without interrupting your reading. No copy-pasting required; the analysis comes to you.

Beyond that, we want to expand Senty's linguistic model beyond adjectives into adverbs, framing language, and passive voice constructions — all common bias vectors that are harder to detect. Further out, a side-by-side comparison mode would let users analyze multiple sources covering the same event and directly contrast how language shifts across outlets.

## Getting Started

### Prerequisites

- Node.js
- Python 3.x
- OpenAI API key

### Frontend

```bash
cd frontend
npm install
npm start
```

### Backend

```bash
cd politi-checker
pip install -r requirements.txt
uvicorn main:app --reload
```

Open [http://localhost:3000](http://localhost:3000) to use the app.
