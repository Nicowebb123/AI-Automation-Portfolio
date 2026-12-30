# AI Email Management Agent

## Project Overview
An AI-powered email management workflow built using n8n and OpenAI. The agent analyzes fictional business emails, identifies urgency, recommends actions, extracts deadlines, and generates draft responses.

## Tools Used
- n8n
- OpenAI
- Google Sheets
- Structured Output Parser

## Key Features
- Automatic email summarization
- Urgency classification
- Deadline extraction
- Recommended actions
- Automated response drafting
- Human review identification
- Automated logging in Google Sheets

## Workflow
1. Receive a fictional email through a manual trigger and Edit Fields node.
2. Analyze the email using the AI Agent.
3. Organize the results using a Structured Output Parser.
4. Record the results in Google Sheets.
5. Manually evaluate the accuracy of the AI-generated results.

## Initial Testing Results

| Metric | Result |
|---|---|
| Emails tested | 10 |
| Urgency accuracy | 100% |
| Action accuracy | 90% |

## Error Identification and Improvement

During testing, the AI incorrectly recommended approving a $5,000 vendor payment without human review.

I improved the AI prompt by adding instructions requiring financial approval requests to be forwarded to an authorized person.

After retesting, the AI correctly recommended forwarding the request and flagged it for human review.

The targeted retest was successful. Full post-improvement accuracy has not yet been measured.

## Skills Demonstrated
- AI agent development
- Workflow automation
- Prompt engineering
- Structured data processing
- AI performance evaluation
- Error identification and correction
- Human-in-the-loop design

## Conclusion
This project demonstrates how AI can assist with business email management while maintaining human oversight for sensitive decisions. The workflow is a prototype tested using fictional emails.
