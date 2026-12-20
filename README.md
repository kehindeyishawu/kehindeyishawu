<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/developer-dark.webp">
  <img src="assets/developer-light.webp" alt="Illustration of Kehinde, a developer in a blazer, typing on a laptop in front of a blue shape with circuit lines." width="260" align="right">
</picture>

# Kehinde Yishawu

**Full-stack web developer in Lagos, Nigeria.** I've spent 5+ years building web applications for nonprofits, educational institutions and startups, with a focus on making them accessible and easy to use. These days I'm going deeper into the infrastructure side: Docker, CI/CD and AWS.

[Portfolio](https://kehinde.yishawu.workers.dev) · [LinkedIn](https://www.linkedin.com/in/kehinde-yishawu)

## Currently building

**[a11y-audit](https://github.com/kehindeyishawu/a11y-audit)**: an accessibility audit dashboard. Submit a web page, and a background worker scans it with axe-core in a real headless browser, stores the results in PostgreSQL, and tracks how the score changes over time. Built to be safe for public use (SSRF protection, rate limits, private results), with CI on every pull request. *In progress: deployment to AWS next.*

```mermaid
flowchart LR
  you([Visitor]) --> web["Next.js dashboard"]
  web --> db[("PostgreSQL")]
  web -- "wake up" --> worker["Worker<br/>Playwright + axe-core"]
  worker --> db
  worker -- "scan, behind an SSRF guard" --> site([Any public web page])
```

## Selected work

- **[Antibiotic resistance in Nigeria](https://github.com/kehindeyishawu/amr-nigeria):** a reproducible analysis of 60,000+ laboratory test results in Python and SQL, presented as an accessible React Router website. [Live site](https://amr.yishawu.workers.dev)
- **Fnmilove Academy:** a 12-page full-stack site with authentication, a payment portal and a database-backed CMS for blog posts, courses and job listings.
- **Institute of African and Diaspora Studies (University of Lagos):** a full website overhaul, 75+ pages redone, about a 10% SEO improvement.
- **Millennium Fellowship (SDG 4):** a learning platform used by 600+ students during COVID-19.
- **Anvaya Feats (Cleveland, Ohio):** web accessibility guides for building inclusive websites.

More, with case studies, on my [portfolio](https://kehinde.yishawu.workers.dev).

## Tools I use

[![TypeScript, JavaScript, Next.js, React, Node.js, Express, Tailwind CSS, PostgreSQL, MongoDB, Prisma, Python, Docker, GitHub Actions, AWS, Cloudflare, Linux](https://skillicons.dev/icons?i=ts,js,nextjs,react,nodejs,express,tailwind,postgres,mongodb,prisma,python,docker,githubactions,aws,cloudflare,linux&perline=8)](https://skillicons.dev)

Also: Drizzle, Playwright, Vitest and Jest, REST and GraphQL APIs, WordPress and Shopify, SEO.

## Interests

Web accessibility, open-source software, Linux, cloud infrastructure, and IoT hardware projects.
