Welcome to the appsec-bot wiki!

## Table of Contents
- [System Architecture](#system-architecture-diagram)
- [Component Descriptions](#component-descriptions)
- [LLM Integration](#how-llm-integration-works)
- [Polling Logic](#polling-logic-overview)
- [Making It Public](#making-it-public-what-form-should-it-take)
- [Design Tradeoffs](#design-tradeoffs-and-learnings)
- [Challenges](#challenges)
- [Enhancements](#enhancements-future-scope-or-next-steps)
- [Improvements](#improvements)


## System architecture diagram (FastAPI + Jira + OpenAI interaction flow)
<pre>
+----------------+       +------------------+       +----------------+
|   Developer    | <---> |   Jira Cloud     | <---> | AppSec Bot     |
|   Comments     |       | (API Polling)    |       | (FastAPI App)  |
+----------------+       +------------------+       +----------------+
                                                           |
                                                           v
                                                    +--------------+
                                                    |  OpenAI API  |
                                                    +--------------+
                                                           |
                                                           v
                                                    +----------------+
                                                    |  Log Handler   |
                                                    | (JSON Logging) |
                                                    +----------------+
</pre>

### High Level Overview (Mermaid Diagram)
<p align="center">
<img src="https://github.com/user-attachments/assets/067e2754-0bc3-4ab3-8053-a2a4b1e059ba" alt="Mermaid_Diagram" height="600">
</p>

## Component descriptions
1. `jira_handler.py`
* Connects to Jira REST API
* Fetches high-risk/critical tickets
* Retrieves and posts comments
* Transitions tickets to "In Testing"

2. `llm_handler.py`
* Contains prompt templates for known vulnerabilities
* Calls OpenAI API for remediation suggestions
* Returns generated response

3. `log_handler.py`
Appends structured logs (ticket ID, comment type, status transition, timestamp)
Exposes logs for rendering in the dashboard

## How LLM integration Works
How and when LLM is invoked
When a developer comment contains remediation-seeking phrases like "need help," "how to fix," or "please help."

What kind of prompt is used?
Static prompt templates stored per vulnerability type (ex. SQL Injection, XSS)

Example:
`"You are a security expert. Please suggest how to remediate a {vuln_type} vulnerability found in the following Jira ticket: {summary}."`

How the vulnerability type is extracted
* From the ticket summary by matching against known keywords (ex. "SQL Injection", "XSS")
* If no match is found: Unknown

Which LLM API is called and how the response is processed.
* Calls OpenAI Completion or Chat API
* Formats response into a Jira comment with prefix: "Remediation suggestion:\n\n..."
* Posts via jira_handler.py

## Polling logic overview
* The bot polls Jira every 60s
* For each high/critical ticket:

* Checks comments
* Posts bot intro if not already posted
* Checks for trigger keywords in recent comments
* Posts LLM response if relevant and not already posted
* If ticket is marked "fixed" in developer comment, transitions it to "In Testing"

## Making It Public: What Form Should It Take?

#### **As a Developer Tool / CLI Utility**
- Can be provided as a script-based bot others can run.
- They clone this repo, set credentials, and start polling their Jira.
- Works great for AppSec teams in startups or small orgs.

#### **As a Jira Extension / App**
- Eventually, can convert this to a Jira Cloud App which could be:
  - OAuth based
  - Installable on the Atlassian Marketplace
  - UI for managing logs and settings inside Jira

#### **As a SaaS Integration (long-term)**
- Host the service ourself.
- Users register and link their Jira with tokens.
- They get automated remediation + logs via a dashboard.


## Design Tradeoffs and Learnings
* Why FastAPI?
Async-ready and lightweight for background polling and serving dashboard

* Why polling vs webhooks?
Primarily because the setup is simpler (especially for internal bots). Secondly, we can avoid needing public endpoints or HTTPS during development. However, can later be replaced with Jira webhooks for real-time updates

* Logging format [file based logging or JSON instead of full DB]
I used structured JSON instead of a full DB for simplicity and portability. It is easy to extend into SQLite or MongoDB later (can used atlas for cloud hosting).

## Challenges
1. Ensuring bot doesn’t post duplicate comments
2. Extracting accurate vuln types from noisy summaries
3. Handling edge cases when Jira tickets are missing labels or comments
4. Avoiding unnecessary LLM calls when remediation is already posted

## Enhancements (Future Scope or next steps)
1. Cloud Deployment
* Dockerize FastAPI app
* Deploy Backend on AWS EC2
* Deploy Frontend on Vercel/Netlify
* Use Let’s Encrypt for HTTPS

2. Public API Gateway + Routing
* Nginx layer
* Create public endpoints such as: /comment /log /statusUpdate
* Enable CORS

3. Jira Cloud App Integration (OAuth 2.0)
* Switch from local creds to OAuth
* Register as installable Jira app

4. Add User Authentication
* JWT based auth layer or else plug Auth0/BetterAuth
* Add user authentication and authorization such that specific team members can trigger bot's actions and access logs that may contain sensitive info.
* By adding login, we may track who triggered which actions (admin), associate logs or API calls w a user ID or role - tracability

5. MongoDB Atlas
* Using managed databases to log and query ticket activity


## Improvements

1. Support multiple Jira instances and users via OAuth tokens
2. Create and expose UI config panels for adjusting severity triggers and model preferences.
3. An advanced log dashboard (currently - simple web dashboard) wherein you can add filters for ticket owner, severity and comment type.
4. Switch to Webhooks for real time reaction (replace polling)
5. Create a prompt feedback loop by allowing devs to rate bot suggestions for quality, that we can use to tune future prompts.

