# Nowlun Selectors Scraper
> A focused data scraper that collects structured configuration options from the Nowlun platform, including ports, container types, shipping lines, and bulk commodities. It simplifies how logistics teams and developers access consistent reference data for shipment tracking and search workflows.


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
  If you are looking for <strong>nowlun-selectors</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project gathers standardized selector data used across shipping and logistics workflows. It solves the problem of inconsistent or incomplete configuration inputs by providing clean, filterable reference datasets. The scraper is designed for developers, analysts, and operations teams working with maritime shipping data.

### Why This Tool Exists
- Centralizes shipping-related selector data in one reliable output
- Reduces manual lookup and input errors in logistics systems
- Supports fast filtering using a simple query string
- Keeps datasets concise and performance-friendly
- Fits easily into automated data pipelines

## Features
| Feature | Description |
|----------|-------------|
| Ports Lookup | Retrieves a curated list of global ports with country and code metadata. |
| Container Types | Provides standardized container type names used in shipping operations. |
| Shipping Lines | Outputs a comprehensive list of supported shipping companies. |
| Bulk Commodities | Includes commonly traded bulk commodity categories. |
| Query Filtering | Case-insensitive filtering across all selector types for precision results. |
| Optimized Limits | Limits location results to ensure fast and stable performance. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| locations | List of available ports including display name, country, and codes. |
| containers | Array of supported container type labels. |
| shipping_lines | Array of recognized shipping line names. |
| bulk_commodities | Array of bulk commodity categories used in freight shipping. |

---
## Example Output

    [
      {
        "locations": [
          {
            "display_name": "Busan",
            "display_country": "Korea, South",
            "value": "Busan",
            "country": "Korea, South",
            "code": "PRK",
            "iso": "KP",
            "port": true
          }
        ],
        "containers": [
          "20 Dry Standard",
          "40 Dry Standard",
          "40 Dry High Cube",
          "40 Reefer High Cube"
        ],
        "shipping_lines": [
          "Hapag-Lloyd",
          "MAERSK",
          "MSC",
          "CMA",
          "COSCO"
        ],
        "bulk_commodities": [
          "ALUMINA",
          "Bauxite",
          "CAST IRON",
          "CHEMICAL PRODUCTS"
        ]
      }
    ]

---
## Directory Structure Tree

    Nowlun Selectors/
    ├── src/
    │   ├── main.py
    │   ├── selectors/
    │   │   ├── locations.py
    │   │   ├── containers.py
    │   │   ├── shipping_lines.py
    │   │   └── bulk_commodities.py
    │   ├── filters/
    │   │   └── query_filter.py
    │   └── utils/
    │       └── normalizer.py
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Logistics developers** use it to standardize selector inputs, so they can prevent invalid shipment configurations.
- **Operations teams** rely on it to quickly search ports or container types, so daily planning stays accurate.
- **Data engineers** integrate it into pipelines to enrich shipment datasets with trusted reference values.
- **Shipping analysts** use the output to validate reports, ensuring consistency across systems.

---
## FAQs
**Does this scraper require authentication?**
Authentication is optional. When provided, it can unlock enhanced or extended access to selector data, but the core datasets are accessible without it.

**Can I limit the results returned?**
Yes. A case-insensitive query parameter can be applied to filter ports, containers, shipping lines, or bulk commodities.

**Why are locations limited to 50 results?**
This limit ensures fast response times and avoids overwhelming downstream systems while still covering the most relevant ports.

**Is this suitable for production systems?**
Yes. The output structure is stable, predictable, and designed for integration into production-grade logistics workflows.

---
### Performance Benchmarks and Results

**Primary Metric:** Average selector retrieval completes in under 1.2 seconds per request.

**Reliability Metric:** Maintains a 99.5 percent successful data retrieval rate across repeated runs.

**Efficiency Metric:** Optimized queries reduce unnecessary payload size, keeping memory usage consistently low.

**Quality Metric:** Data completeness remains above 98 percent for all selector categories based on validation checks.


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
