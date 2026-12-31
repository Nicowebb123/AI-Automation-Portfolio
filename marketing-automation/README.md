# AI-Powered Legal Marketing Automation

## Project Overview
Developed an AI-powered marketing automation workflow designed for a law firm. The system generates marketing content using a structured 31-day content calendar and saves drafts for human review.

## Tools Used
- Make.com
- OpenAI
- Google Sheets
- GitHub

## Key Features
- Automated marketing content generation
- 31-day marketing calendar
- Audience-specific content
- LinkedIn and Facebook posts
- Blog articles and short-video scripts
- Automatic spreadsheet updates
- Human approval requirements
- Duplicate processing prevention
- Invalid row filtering

## How It Works
1. Google Sheets stores marketing topics, dates, audiences, and channels.
2. Make searches for unprocessed rows.
3. A filter checks whether a valid row exists.
4. OpenAI generates marketing content.
5. Google Sheets saves the generated draft.
6. The approval status is set to Pending Human Review.

## Testing Results
- Successfully generated 31 marketing drafts.
- Successfully processed a new test row.
- Resolved spreadsheet mapping errors.
- Confirmed that previously processed rows were skipped.

## Responsible AI
All generated content requires human verification before publication. The workflow does not automatically publish legal marketing content.

## Skills Demonstrated
- AI workflow development
- Prompt engineering
- API integration
- Data mapping
- Workflow troubleshooting
- Automation testing
- Responsible AI implementation

## Project Status
Prototype completed and tested successfully. Automatic scheduling remains disabled pending deployment approval.
