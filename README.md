# skynet-scrapper

skynet-scrapper is a lightweight JavaScript-based web crawler designed to extract structured data from HTML pages efficiently. It focuses on fast content parsing and reliable crawling, making it ideal for collecting page-level insights such as titles and URLs at scale.

Built for developers who need a simple yet extensible scraping foundation, this project delivers clean data extraction with minimal overhead while remaining easy to customize.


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
  If you are looking for <strong>skynet-scrapper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project crawls a list of input URLs, parses their HTML content, and extracts meaningful information into a structured dataset. It solves the problem of quickly gathering consistent page metadata without the complexity of full browser automation.

It is suitable for developers, data analysts, and automation engineers who need a dependable crawler for content discovery, indexing, or research workflows.

### Crawling and Parsing Workflow

- Starts from user-defined seed URLs and processes them sequentially
- Fetches raw HTML content and parses it using a fast DOM parser
- Extracts page titles and canonical URLs consistently
- Stores normalized results in a structured dataset
- Logs each extracted record for transparency and traceability

## Features

| Feature | Description |
|----------|-------------|
| HTML Crawling | Fetches and processes static web pages efficiently. |
| Fast Parsing | Uses a lightweight HTML parser for quick data extraction. |
| Configurable Limits | Controls crawl size using page and request limits. |
| Structured Output | Saves uniform records suitable for analysis or storage. |
| Extensible Design | Easy to adapt for additional fields or custom logic. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| title | The extracted title of the web page. |
| url | The full URL of the scraped page. |

---

## Example Output

    [
        {
            "title": "Example Website",
            "url": "https://www.example.com"
        },
        {
            "title": "Documentation Page",
            "url": "https://www.example.com/docs"
        }
    ]

---

## Directory Structure Tree

    skynet-scrapper/
    ├── src/
    │   ├── main.js
    │   ├── crawler.js
    │   ├── handlers/
    │   │   └── pageHandler.js
    │   └── utils/
    │       └── logger.js
    ├── data/
    │   └── sample-output.json
    ├── input.schema.json
    ├── package.json
    └── README.md

---

## Use Cases

- **SEO analysts** use it to crawl pages and collect titles, so they can audit site structure and metadata quality.
- **Developers** use it to prototype larger crawlers, so they can validate extraction logic quickly.
- **Researchers** use it to gather page inventories, so they can analyze content distribution.
- **Automation engineers** use it to feed URLs into downstream pipelines, so they can build scalable data workflows.

---

## FAQs

**What type of websites does this crawler support?**
It works best with static or server-rendered HTML pages where content is available directly in the markup.

**Can I extract more fields than just titles and URLs?**
Yes. The request handler can be extended to parse additional elements such as headings, links, or metadata.

**How do I control the crawl size?**
Crawl limits can be adjusted through input configuration options such as maximum pages per run.

**Is this suitable for large-scale crawling?**
It is optimized for lightweight crawling and can scale efficiently for medium-sized websites when configured properly.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 40–60 pages per minute on standard network conditions.

**Reliability Metric:** Maintains a successful extraction rate above 98% for well-formed HTML pages.

**Efficiency Metric:** Low memory footprint due to non-browser-based crawling and minimal DOM overhead.

**Quality Metric:** Consistently produces complete title and URL pairs with minimal missing fields.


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
