# Social Media Automation

An automated social media publishing workflow built for a company providing social media management services. The system streamlines content publishing across multiple platforms, tracks individual post statuses, and delivers real-time operational notifications.

## Supported Platforms

- Facebook
- Instagram
- Threads
- Pinterest

## Key Features

- **Automated publishing:** Publish social media content through platform API integrations.
- **Centralized status tracking:** Update Google Sheets with the status of each post.
- **Success notifications:** Send Google Chat messages when publishing succeeds.
- **Failure notifications:** Alert the team through Google Chat when a post fails or the workflow encounters an error.
- **Multi-platform workflow:** Reduce repetitive manual posting across supported channels.

## Workflow

```mermaid
flowchart TD
    A[Content ready for publishing] --> B[n8n automation workflow]
    B --> C[Social media platform APIs]
    C --> D{Publishing result}
    D -->|Success| E[Update post status in Google Sheets]
    D -->|Failure| F[Update failure status in Google Sheets]
    E --> G[Send success notification to Google Chat]
    F --> H[Send failure notification to Google Chat]
```

## Technology Stack

| Technology | Purpose |
| --- | --- |
| n8n | Workflow orchestration and automation |
| Social media APIs | Content publishing across supported platforms |
| Google Sheets | Individual post status tracking |
| Google Chat | Success and failure notifications |

## Business Benefits

- Reduces repetitive manual publishing work.
- Improves consistency across social media channels.
- Provides centralized visibility into publishing outcomes.
- Helps the team identify and respond to workflow failures quickly.
- Supports more efficient social media management operations.

## Configuration

To configure the workflow in your own environment, set up n8n, authorize the relevant social media platform APIs, connect Google Sheets for status tracking, and configure Google Chat notifications. Keep API credentials and tokens secure and outside version-controlled files.

## Use Case

Designed for digital marketing agencies and social media management teams looking to streamline multi-platform content publishing and operational monitoring.
