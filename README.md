# Subito.it Real Estate Scraper
> Extract structured and up-to-date real estate listings from Italy’s largest classifieds platform. This project helps professionals collect private and agency property data, monitor prices, and generate high-quality real estate leads efficiently.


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
  If you are looking for <strong>subito-it-real-estate-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project collects detailed real estate listings from Subito.it and converts them into clean, structured datasets.
It solves the problem of manual property research and fragmented data collection.
It is built for agencies, investors, analysts, and property professionals working with the Italian market.

### Italian Real Estate Data Extraction
- Supports both private sellers and real estate agencies
- Captures pricing, location, and technical property features
- Designed for scalable data collection and analysis
- Outputs data ready for CRM, analytics, or internal tools

## Features
| Feature | Description |
|----------|-------------|
| Private seller filter | Focus exclusively on listings from private owners with contact details. |
| Agency profiling | Extract agency metadata including address, website, and active listings. |
| Price monitoring | Track prices, price per sqm, and market trends across regions. |
| Location intelligence | Capture city, province, region, and GPS coordinates. |
| Media extraction | Collect full image galleries for each listing. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| title | Listing title as shown on the platform. |
| description | Full property description text. |
| price | Advertised property price and numeric value. |
| price_per_sqm | Calculated price per square meter. |
| location | City, province, region, and coordinates. |
| features | Rooms, size, floor, amenities, and energy class. |
| images | Array of image URLs. |
| advertiser | Private seller or agency details. |
| publication_date | Original listing publication timestamp. |

---
## Example Output

    [
          {
            "subito_category": "Immobili",
            "type": "In vendita",
            "request_url": "https://www.subito.it/appartamenti/pomezia-via-santore-santarosa-monolocale-mq-40-c-roma-609705592.htm",
            "listing_category": "Appartamenti",
            "publication_date": {
              "iso": "2025-07-17T07:16:51.000Z",
              "date": "2025-07-17",
              "time": "09:16:51",
              "timestamp": 1752736611000
            },
            "title": "Pomezia Via Santore Santarosa Monolocale mq. 40 c",
            "price": {
              "label": "75000 €",
              "value": 75000
            },
            "location": {
              "city": "Pomezia",
              "province": "Roma",
              "region": "Lazio",
              "coordinates": {
                "latitude": 41.6694638,
                "longitude": 12.503017
              }
            },
            "features": {
              "rooms": 1,
              "bathrooms": 1,
              "size_sqm": 40,
              "furnished": true,
              "balcony": true,
              "elevator": true,
              "energy_class": "F"
            },
            "advertiser": {
              "type": "azienda",
              "name": "Heimat Immobiliare Srls",
              "website": "http://www.heimatimmobiliare.it/"
            }
          }
        ]

---
## Directory Structure Tree

    Subito.it Real Estate Scraper/
    ├── src/
    │   ├── main.py
    │   ├── parsers/
    │   │   ├── listing_parser.py
    │   │   └── advertiser_parser.py
    │   ├── utils/
    │   │   ├── date_utils.py
    │   │   └── location_utils.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input_urls.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Real estate agencies** use it to source new private listings, so they can expand acquisition pipelines.
- **Investors** use it to identify off-market opportunities, so they can reduce purchase costs.
- **Property finders** use it to match client requirements, so they can deliver faster results.
- **Market analysts** use it to study pricing trends, so they can identify high-growth areas.

---
## FAQs
**Can this project extract only private seller listings?**
Yes, a dedicated filter allows collecting listings exclusively from private advertisers when available.

**Does it include contact information?**
For private sellers, name and phone number are included when published. Agency listings include business details.

**Is the data suitable for CRM systems?**
Yes, the structured output is designed for easy integration into CRMs and analytics platforms.

**Can it handle large volumes of listings?**
The architecture supports high-volume extraction with stable performance across regions.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of listings per hour depending on listing complexity.

**Reliability Metric:** Consistently maintains a high success rate on active listings.

**Efficiency Metric:** Optimized parsing minimizes redundant requests and resource usage.

**Quality Metric:** High data completeness across pricing, location, and property features.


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
