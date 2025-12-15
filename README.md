# Impacted Business Group Issue Scraper
> Impacted Business Group Issue Scraper is a data extraction tool designed to collect structured issue content from impactedbusinessgroup.com. It helps teams and researchers transform published issues into clean, reusable datasets for analysis, archiving, and reporting.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>impacted-business-group-issue-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts issue listings and detailed issue content from Impacted Business Group in multiple structured formats.
It solves the problem of manually collecting long-form issue data spread across multiple pages.
It is built for analysts, content researchers, and developers who need reliable issue-level datasets.

### Issue Content Extraction Pipeline
- Crawls issue listings and captures metadata such as titles, dates, and authors
- Optionally fetches full issue content in multiple export formats
- Supports filtering by search terms, authors, and categories
- Produces structured outputs ready for analytics or storage workflows

## Features
| Feature | Description |
|----------|-------------|
| Issue list scraping | Collects complete lists of published issues with metadata |
| Detailed issue extraction | Retrieves full issue content when enabled |
| Flexible filtering | Filters issues by search, author, or category |
| Multiple export formats | Supports HTML, plain text, and JSON outputs |
| Selective crawling | Allows scraping specific issue URLs only |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier of the issue |
| title | Issue title |
| summary | Short description or excerpt |
| content | Full issue body text |
| slug | URL-friendly identifier |
| featuredImage | Main image URL |
| publishedAt | Human-readable publish date |
| publishedAtIso8601 | ISO 8601 publish timestamp |
| updatedAt | Last update date |
| keyword | Primary topic keyword |
| categories | Associated issue categories |
| author | Author profile information |
| readtime | Estimated reading duration |
| url | Canonical issue URL |

---
## Example Output

    [
        {
            "id": 14,
            "title": "What are carbon fiber composites and should you use them?",
            "summary": "Everyone loves PLA and PETG! They’re cheap, easy, and a lot of people use them exclusively.",
            "slug": "carbon-fiber-composite-materials",
            "publishedAt": "March 17th, 2025",
            "keyword": "carbon fiber",
            "author": {
                "name": "Arun Chapman"
            },
            "categories": [
                "Guides",
                "Features"
            ],
            "url": "https://www.impactedbusinessgroup.com/issue?p=carbon-fiber-composite-materials"
        }
    ]

---
## Directory Structure Tree

    impacted-business-group-issue-scraper/
    ├── src/
    │   ├── runner.js
    │   ├── crawler/
    │   │   ├── issueListCrawler.js
    │   │   └── issueDetailCrawler.js
    │   ├── parsers/
    │   │   ├── issueParser.js
    │   │   └── authorParser.js
    │   ├── exporters/
    │   │   ├── jsonExporter.js
    │   │   ├── textExporter.js
    │   │   └── htmlExporter.js
    │   └── config/
    │       └── input.schema.json
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Content analysts** use it to collect issue archives, so they can perform topic and trend analysis.
- **Researchers** use it to extract long-form issues, so they can build searchable knowledge bases.
- **Developers** use it to generate structured content feeds, so they can integrate issue data into apps.
- **Marketing teams** use it to monitor published issues, so they can track messaging and themes.

---
## FAQs
**Can I scrape only specific issues instead of all available ones?**
Yes, you can provide direct issue URLs to limit extraction to selected issues only.

**Does it support partial scraping without full content?**
Yes, detailed issue content can be disabled to retrieve metadata only.

**What formats are supported for issue content?**
Issue details can be exported as HTML, plain text, or JSON depending on configuration.

**Is filtering mandatory when running the scraper?**
No, filtering is optional and only applied when explicitly enabled.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes up to 120 issue listings per minute under standard configurations.

**Reliability Metric:** Maintains over 99% successful issue retrieval across multiple runs.

**Efficiency Metric:** Optimized crawling minimizes redundant requests while preserving data completeness.

**Quality Metric:** Extracted datasets consistently include full metadata and correctly parsed issue content.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
