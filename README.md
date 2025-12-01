# Jobs Scraper

Extract job listings from job platforms. Get detailed information about job postings including salaries, locations, requirements, and company details. Perfect for job seekers, recruiters, and labor market researchers.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-U9irfMz0bxZ5FBIjw-JfHH0K19u1-Group-56.png" alt="Austrian Jobs Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/jobs-scraper-12Ycs0PX" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


👋 Welcome to the Jobs Scraper, an actor designed to help you gather job listings from job platforms! With this actor, you can easily search for jobs across different industries and locations.

## Introduction

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.7` |
| **Last Update** | Dec 1, 2025 |

---



The Jobs Scraper is a web scraping tool designed to extract job listings from job platforms. It was created to make it easier for job seekers, recruiters, and researchers to find and analyze available job opportunities.


## 💻 Integration Examples

This repository includes example code showing how to integrate the `jobs-scraper-12Ycs0PX` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## Use Cases

Here are some typical scenarios in which the Jobs Scraper can be useful:

- **Job Seekers** can use the scraper to find available positions matching their skills and preferences
- **Recruiters** can use the scraper to monitor competitor job postings and market rates
- **HR Professionals** can use the scraper to analyze job market trends and salary ranges
- **Market Researchers** can use the scraper to gather data on employment trends

## Input 📥

To use this actor, you need to provide the following input:

- Field: **query**
  - Type: string
  - Required: No
  - Description: Search query
  - Example: "software developer"
  - Default: "software developer"
- Field: **location**
  - Type: string
  - Required: No
  - Description: Location
  - Example: "New York"
  - Default: "New York"
- Field: **startUrls**
  - Type: array
  - Required: No
  - Description: List of job URLs to scrape
  - Example: `[{"url": "https://example-job-site.com/jobs/software-developer/city"}]`
- Field: **maxItems**
  - Type: integer
  - Required: No
  - Description: Maximum number of items to scrape
  - Default: 10

## Output 📤

An example output looks like this:

```json
{
  "id": "12345",
  "url": "https://example-job-site.com/jobs/12345",
  "applyUrl": "https://example-job-site.com/jobs/12345/apply",
  "title": "Senior Software Developer (m/w/d)",
  "time": "Full-time",
  "salary": "$60,000 - 80,000/year",
  "level": "Experienced",
  "location": "New York, NY",
  "dateText": "2 days ago",
  "date": "2024-03-15T14:30:00.000Z",
  "company": "Example Tech Company",
  "companyLink": "https://example-job-site.com/companies/example-tech",
  "companyEmployees": "50-100",
  "mainLocation": "New York",
  "logoUrl": "https://example-job-site.com/companies/logos/example-tech.png",
  "description": "We are looking for a Senior Software Developer to join our team..."
}
```

## How many listings can the Jobs Scraper extract?

The Jobs Scraper uses pagination to extract all job listings from job platforms. You can control the number of listings to scrape by setting the `maxItems` input parameter. If you don't set the `maxItems` parameter, the scraper will extract all available listings that match your search criteria.

## Why use the Jobs Scraper?

- ⚡️ **Fast** - The scraper is fast and efficient, allowing you to scrape job listings in a programmatic way.

- 🤙 **Easy to use** - The scraper is easy to use and requires no coding knowledge. All you need to do is input your search criteria and the scraper will do the rest.

- ☑️ **Well-Maintained** - The scraper is maintained by the Lexis Solutions team, ensuring that it is always up-to-date and working properly.

## FAQ 💬

- **What is this scraper for?**

  This scraper extracts job listings from job platforms, connecting job seekers with employers across various industries. It offers access to comprehensive databases of job listings from companies.

- **How can I find jobs using this scraper?**

  You can find jobs by using the scraper with specific search criteria. The scraper automates the process of extracting listings based on your specified input parameters.

- **Can I use this scraper to apply for jobs?**

  No, this scraper is intended for data extraction and analysis purposes only. It should not be used to apply for jobs or otherwise interact with job platforms' websites.

- **What types of jobs can this scraper find?**

  This scraper can find any type of job listed on supported job platforms, including:

  - Full-time positions
  - Part-time positions
  - Internships
  - Apprenticeships
  - Entry-level positions
  - Management positions

- **What if the website changes?**

  It is possible that changes to the website's structure or code may break the scraper. In this case, the scraper will need to be updated to reflect the changes in order to continue working properly. It is important to regularly monitor the website for any changes that may impact the scraper's functionality and update it as needed.

## Need to scrape other job platforms?

Here are some other job platform scrapers you might find useful:

- Germany 🇩🇪

  - [Arbeitsagentur Scraper](https://apify.com/lexis-solutions/bundesagentur-fur-arbeit-arbeitsagentur-scraper)

- Netherlands 🇳🇱

  - [Werk.nl Scraper](https://apify.com/lexis-solutions/werk-nl-scraper)

- United Kingdom 🇬🇧

  - [Reed.co.uk Scraper](https://apify.com/lexis-solutions/reed-co-uk-scraper)
  - [TotalJobs Scraper](https://apify.com/lexis-solutions/totaljobs-scraper)

- France 🇫🇷

  - [HelloWork Scraper](https://apify.com/lexis-solutions/hellowork-scraper)

- Sweden 🇸🇪

  - [Arbetsformedlingen Scraper](https://apify.com/lexis-solutions/arbetsformedlingen-se-scraper)

- Switzerland 🇨🇭

  - [Jobs.ch Scraper](https://apify.com/lexis-solutions/jobs-ch-scraper)

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!
