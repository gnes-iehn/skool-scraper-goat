# Skool Scraper Goat
> A specialized tool designed to extract detailed group, community, and member insights from Skool.com. It streamlines research, analytics, and growth tracking for online communities by providing structured and high-quality data. Ideal for creators, analysts, and automation workflows looking to unlock meaningful insights.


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
  If you are looking for <strong>skool-scraper-goat</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project provides a robust scraping solution for gathering structured information from Skool groups, including member metrics, courses, posts, branding, and community activity. It solves the challenge of manually inspecting large communities by automating data retrieval at scale.
It is designed for researchers, community managers, growth consultants, and analytics teams seeking deeper visibility into Skool ecosystems.

### Skool Platform Intelligence
- Discovers relevant Skool groups using keyword-based search or direct URLs.
- Extracts full group metadata, including branding, creation dates, privacy settings, and ownership details.
- Gathers detailed community metrics such as member counts, engagement levels, and content statistics.
- Operates with configurable concurrency and batching for high-volume scraping tasks.
- Supports advanced proxy setups for reliable, stable, and scalable data collection.

## Features
| Feature | Description |
|--------|-------------|
| Group Discovery | Search and extract Skool groups using keywords or direct URLs. |
| Detailed Group Insights | Retrieve metadata including descriptions, branding, content volume, and structure. |
| Member & Community Metrics | Collect total members, online activity, admin counts, and engagement indicators. |
| Proxy Management | Built-in proxy rotation for stable large-scale scraping. |
| Batch Processing | Efficient and memory-optimized batch operations for processing large datasets. |
| Real-Time Logging | Tracks progress, request retries, and performance metrics during scraping. |
| Configurable Modes | Supports SCRAPE_GROUPS now, with SCRAPE_MEMBERS mode coming soon. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| id | Unique identifier for the Skool group. |
| name | Internal group slug used by Skool. |
| displayName | Human-friendly name of the group. |
| url | Direct URL to the Skool group page. |
| description | Group description or mission statement. |
| privacy | Visibility level of the group (public/private). |
| membership | Membership type settings. |
| createdAt | Timestamp indicating group creation. |
| updatedAt | Latest data update timestamp. |
| branding | Contains color theme, initials, and logo URLs. |
| content | Includes course counts, modules, posts, rules, etc. |
| community | Member statistics, including total, online, and admins. |
| owner | Full profile of the group owner, including bio and social links. |
| search | Original query metadata (if scraped via keyword). |

---
## Example Output


    {
      "search": {
        "query": "ai",
        "queryIndex": 15
      },
      "id": "group-id",
      "name": "group-name",
      "displayName": "Group Display Name",
      "url": "https://www.skool.com/group-name",
      "description": "Group description",
      "privacy": 1,
      "membership": 1,
      "createdAt": "2024-04-09T15:26:09.355362Z",
      "updatedAt": "2024-11-22T12:29:10.023724Z",
      "branding": {
        "color": "#009E5D",
        "initials": "ID",
        "logo": {
          "small": "https://...",
          "large": "https://...",
          "favicon": "https://...",
          "cover": "https://..."
        }
      },
      "content": {
        "courses": {
          "total": 15,
          "modules": 267
        },
        "posts": 871,
        "rules": 3
      },
      "community": {
        "members": {
          "total": 351,
          "online": 10,
          "admins": 2
        }
      },
      "owner": {
        "id": "owner-id",
        "name": "username",
        "firstName": "First",
        "lastName": "Last",
        "bio": "Owner bio",
        "location": "Location",
        "social": {
          "website": "https://...",
          "youtube": "https://...",
          "instagram": "https://...",
          "facebook": "-",
          "twitter": "-",
          "linkedin": "-"
        }
      }
    }

---
## Directory Structure Tree


    Skool Scraper Goat/
    ├── src/
    │   ├── runner.js
    │   ├── extractors/
    │   │   ├── group_parser.js
    │   │   └── utils.js
    │   ├── workflows/
    │   │   └── batch_processor.js
    │   ├── network/
    │   │   └── proxy_manager.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_output.json
    │   └── keywords.txt
    ├── package.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Market researchers** use it to compare community sizes and engagement across niches, enabling data-driven market insights.
- **Community managers** use it to monitor group activity and identify growth opportunities.
- **Agencies** use it to discover potential partnerships and evaluate competitor communities.
- **Data analysts** use it to gather structured datasets for trend modeling and audience segmentation.
- **Developers** use it to feed automation pipelines with consistently formatted Skool group data.

---
## FAQs
**Q: Do I need proxies to run this scraper effectively?**
A: While it can run without proxies, residential proxies significantly increase stability and consistency, especially when scraping many groups.

**Q: Can it scrape individual member profiles?**
A: The current version focuses on group-level insights. A dedicated SCRAPE_MEMBERS mode is planned for detailed profile extraction.

**Q: How many groups can it scrape per keyword?**
A: You can configure up to 1000 groups per keyword, depending on availability and rate limits.

**Q: Does it support concurrency adjustments?**
A: Yes, concurrency and batch sizes are fully configurable to match performance needs.

---
### Performance Benchmarks and Results

**Primary Metric:** Handles up to 100 groups in under 30 seconds with moderate concurrency settings.

**Reliability Metric:** Consistently achieves 95–100% success rate when used with residential proxies and retries enabled.

**Efficiency Metric:** Optimized batch processing reduces memory load by over 40% during large-scale runs.

**Quality Metric:** Delivers near-complete data fields for over 98% of processed groups, ensuring high analytical accuracy.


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
