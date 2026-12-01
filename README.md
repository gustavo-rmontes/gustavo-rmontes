# Gustavo Ribeiro Montes

**Software Engineer · Applied AI & Backend**

I build AI systems and take them to production: LLM pipelines, voice agents, and the backends behind them. I currently work at Sales Impact in São Paulo, Brazil, turning sales team workflows into software.

[LinkedIn](https://www.linkedin.com/in/gustavo-ribeiro-montes/) · [Email](mailto:gustavoribeiromontes@gmail.com)

## What I build

My professional code is private. These are three of the systems I work on:

### LLM call evaluation

*Python, PostgreSQL, OpenAI · sole author of the scoring module*

Evaluates sales calls against a checklist, running in production.

- The LLM returns structured output under a strict JSON schema, and deterministic code calculates the score.
- Quotes used to support a rating are matched against the transcript. If a quote isn't found, the rating is downgraded.
- Results are compared with a human-labeled reference set, with a target for each type of decision.

### Voice agent training platform

*TypeScript, Next.js, PostgreSQL, ElevenLabs, OpenAI · main developer*

A multi-tenant platform where sales reps practice calls with AI voice agents.

- Webhooks verified with HMAC-SHA256 receive each finished call and start the LLM analysis.
- An MCP server secured with OAuth and PKCE lets AI assistants create and test training agents.

### Sales coaching platform

*TypeScript, Next.js, Prisma, PostgreSQL, Azure · main developer*

Turns call evaluations into coaching, with separate views for admins, managers, and sales reps. Deployed to Azure App Service with GitHub Actions.

## Selected projects

- **[Sales Agents System](https://github.com/gustavo-rmontes/sales-agents-sys):** an MVP that takes a company's name and website and returns a company summary, its competitors, and a personalized outreach message. Four CrewAI agents run in sequence behind a FastAPI API. *Python, FastAPI, CrewAI, Gemini*
- **[Pedestrian infrastructure in São Paulo](https://github.com/gustavo-rmontes/TCC):** my bachelor's thesis, which uses open travel survey and geospatial data to identify sidewalks that need public intervention. *Python, Pandas, GeoPandas*

## Stack

- **AI:** OpenAI API, structured outputs, LLM evaluation, CrewAI, LangChain, MCP, ElevenLabs
- **Backend:** Python, FastAPI, TypeScript, Node.js, Next.js, PostgreSQL, Prisma
- **Cloud & CI/CD:** Azure (App Service, Azure SQL, Blob Storage), GitHub Actions
- **Frontend:** React, Tailwind CSS

## Education & languages

- B.Sc. in Computer Science, São Paulo State University (UNESP), 2025
- Portuguese (native), English (advanced)
