# Darwin Lead Generation Research

## About

Darwin Lead Generation Research is an individual-developer project for evaluating local-service markets and identifying potential lead-generation opportunities.

The system combines advertising data, market research, local business information, web research, and AI analysis to produce a structured assessment of a market.

The goal is to help determine whether a local-service market may have sufficient demand, competition, commercial activity, and lead-generation potential to justify further research.

## How It Works

The system uses an n8n automation workflow to collect and process information from multiple sources.

The planned research pipeline includes:

1. Google Ads API — Google Ads account and reporting data used as part of market analysis
2. Google Trends — interest and trend analysis
3. Google Places — local business and market analysis
4. Meta Ad Library — advertising activity and competitive research
5. Web research — additional market and business information
6. AI analysis — analysis and summarization of the collected evidence

The collected information is normalized and evaluated by the workflow.

The output is a structured market research report containing findings, supporting evidence, competitive observations, and an overall lead-generation opportunity assessment.

## Research Factors

The analysis may consider factors such as:

- Market demand
- Search and advertising activity
- Competition
- Local business availability
- Customer value
- Marketing activity
- Local targeting opportunities
- Recurring demand
- Lead-generation potential
- Commercial viability
- Regulatory considerations

## Intended Users

The project is being developed initially by an individual developer for research and development.

The longer-term intended audience may include:

- Small businesses
- Marketing agencies
- Lead-generation operators
- Entrepreneurs
- Market researchers

## Current Status

The project is currently under development.

The n8n automation workflow is being tested and the data-processing architecture is being developed before production use.

Google Ads API access is being configured as one component of the broader research system.

## Technology

- n8n
- Google Ads API
- Google Trends
- Google Places
- Meta Ad Library
- Web research APIs
- AI/LLM analysis
- Google Sheets
