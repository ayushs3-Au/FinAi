# FinAi: Scope and Architecture

## Goals
- Combine personal/market financial data with AI to give clear, explainable insights.
- Let users import transactions, track a portfolio, and ask questions in plain language.
- Keep user data private and secure by default.

## Target users
- Individuals who want to understand their spending and investments.
- Early-stage investors who want simple, AI-summarized portfolio analysis.

## In scope (v1.0)
- Transaction import (CSV) and market price ingestion.
- AI categorization, spending insights and anomaly flags.
- Conversational assistant over the user's own data.
- Web dashboard with charts.

## Out of scope (v1.0)
- Executing trades or moving money.
- Personalized regulated financial advice (outputs carry a "not financial advice" disclaimer).
- Native mobile apps.

## High-level architecture
```
+-----------+      +-------------+      +------------------+
|  Frontend | <--> |   Backend   | <--> |    Database      |
|  (web UI) |      |  REST API   |      | (users, txns,    |
+-----------+      +------+------+      |  assets, prices) |
                          |             +------------------+
              +-----------+-----------+
              |                       |
      +-------v-------+       +-------v--------+
      |  Data layer   |       |    AI layer    |
      | market APIs,  |       | LLM + analysis |
      | CSV importer, |       | (categorize,   |
      | scheduler     |       |  insights, chat)|
      +---------------+       +----------------+
```

### Components
- **Frontend**: dashboard, charts, chat UI, authentication (Milestone 4).
- **Backend API**: auth, data access, orchestration of data and AI layers.
- **Data layer**: market data fetching, file importers, validation, scheduled refresh (Milestone 2).
- **AI layer**: transaction categorization, anomaly detection, portfolio analysis, chat assistant, plus an evaluation suite (Milestone 3).
- **Database**: relational store for users, accounts, transactions, assets and price history.

## Key principles
- Secrets only via environment variables; never committed.
- AI outputs are evaluated and labeled as informational.
- Sensitive data encrypted at rest and in transit.

## Open decisions
- Final choice of frontend framework, backend language and database engine.
- Market data provider and LLM provider.
