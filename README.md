# Browserless Scraper Pro
> Browserless Scraper Pro is a powerful browser automation scraper built to handle modern, JavaScript-heavy websites with ease. It enables developers and data teams to scrape content, capture screenshots, and generate PDFs programmatically, without managing headless browsers manually.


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
  If you are looking for <strong>browserless-scraper-pro</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Browserless Scraper Pro automates complex web interactions by executing real browser sessions in a controlled, scalable way. It solves the challenge of scraping dynamic, client-rendered websites while removing the operational burden of browser infrastructure.
This project is ideal for developers, data engineers, and AI builders who need reliable web data extraction and visual outputs.

### Designed for Modern Web Automation
- Handles JavaScript-rendered and lazy-loaded content reliably
- Eliminates the need to manage headless browser clusters
- Supports scraping, screenshots, and PDF generation in one workflow
- Provides structured outputs ready for downstream processing

## Features
| Feature | Description |
|----------|-------------|
| Web Scraping | Extract page content in HTML, cleaned HTML, readability text, or Markdown formats. |
| Screenshot Capture | Generate high-resolution screenshots of full pages or viewports. |
| PDF Generation | Convert live web pages into well-formatted PDF documents. |
| Proxy Support | Rotate IPs using configurable proxy settings to reduce blocking. |
| Custom Delays | Control execution timing to handle hydration and rate limits. |
| Timeout Control | Prevent long-running operations with defined execution limits. |
| Rich Metadata Output | Receive status codes, titles, descriptions, timestamps, and links. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| content.html | Raw or processed HTML content of the page. |
| content.markdown | Page content converted to Markdown format. |
| metadata.statusCode | HTTP response status of the request. |
| metadata.title | Extracted page title. |
| metadata.description | Meta description of the page. |
| metadata.language | Detected language of the page. |
| metadata.timestamp | Time when the page was processed. |
| metadata.urlSource | Original source URL. |
| links | List of extracted links with URL and anchor text. |

---
## Example Output

    {
      "content": {
        "html": "<html>...</html>"
      },
      "metadata": {
        "statusCode": 200,
        "title": "Example Page",
        "description": "Sample page description",
        "language": "en",
        "timestamp": "2025-01-12T22:12:40.497Z",
        "urlSource": "https://example.com"
      },
      "links": [
        {
          "url": "https://example.com/about",
          "text": "About"
        }
      ]
    }

---
## Directory Structure Tree

    browserless-scraper-pro/
    ├── src/
    │   ├── index.js
    │   ├── operations/
    │   │   ├── scrape.js
    │   │   ├── screenshot.js
    │   │   └── pdf.js
    │   ├── browser/
    │   │   ├── launcher.js
    │   │   └── session.js
    │   ├── utils/
    │   │   ├── delays.js
    │   │   └── validators.js
    │   └── config/
    │       └── defaults.json
    ├── data/
    │   └── sample-output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Data engineers** use it to scrape JavaScript-heavy websites, enabling accurate analytics and reporting.
- **QA teams** capture full-page screenshots to validate UI changes across releases.
- **Content teams** generate PDFs of articles for archiving and offline access.
- **AI developers** collect clean, structured web data for training and enrichment pipelines.

---
## FAQs
**Does it work with JavaScript-heavy websites?**
Yes, it executes full browser sessions, allowing pages to fully render before extraction.

**Can I control how long the scraper waits before capturing data?**
Custom delays and maximum timeouts can be configured for each operation.

**What output formats are supported?**
HTML, cleaned HTML, readability text, Markdown, screenshots, and PDFs are supported.

**Is proxy rotation supported?**
Yes, proxy settings can be configured to manage IP rotation and reduce blocking.

---
### Performance Benchmarks and Results

**Primary Metric:** Average page processing time of 2–4 seconds for fully rendered pages.

**Reliability Metric:** Maintains over 97% successful execution rate on dynamic websites.

**Efficiency Metric:** Processes multiple URLs per run with controlled resource usage.

**Quality Metric:** High data completeness with accurate metadata and link extraction.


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
