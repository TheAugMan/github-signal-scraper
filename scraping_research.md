# GitHub Scraping Research: Methods, Legal Constraints & Best Practices

## Date: March 11, 2026
## Project: AI/Finance/Crypto Investment Signal Scraper

---

## 1. Scraping Methods Comparison Table

| Method | Rate Limit | Auth Required | Data Quality | Complexity | Best For |
|---|---|---|---|---|---|
| **GitHub REST API** | 5,000 req/hr (auth), 60/hr (unauth) | Optional (recommended) | Structured JSON | Low | Repo metadata, search, stars, topics |
| **GitHub GraphQL API** | 5,000 points/hr | Required | Precise field selection | Medium | Complex nested queries, reducing over-fetching |
| **Web Scraping (BeautifulSoup/Scrapy)** | No official limit (IP-based throttling) | No | Unstructured HTML | High | Data not available via API |
| **PyGithub Library** | Inherits REST API limits | Yes (token) | Pythonic objects | Low | Rapid prototyping, Pythonic interface |
| **GitHub CLI (gh)** | Inherits REST API limits | Yes (gh auth) | JSON/text output | Low | Quick ad-hoc queries, scripting |

### Method Details

**Method 1: GitHub REST API (RECOMMENDED PRIMARY)**
- Endpoint: `GET /search/repositories?q={query}&sort=stars&order=desc&per_page=100`
- Max 1,000 results per search query
- Max 100 results per page
- Search-specific rate limit: 30 req/min (authenticated), 10 req/min (unauthenticated)
- Supports qualifiers: language, topic, stars, forks, created, pushed, size
- Response includes: id, name, full_name, description, stars, forks, language, topics, license, created_at, updated_at, pushed_at

**Method 2: GitHub GraphQL API (RECOMMENDED FOR DEEP DATA)**
- Single endpoint: `POST /graphql`
- Request only needed fields (reduces bandwidth)
- Supports nested queries (repo -> commits -> author in one call)
- Cost-based rate limiting (5,000 points/hr)
- Better for fetching README content, commit history, contributor data

**Method 3: Web Scraping with BeautifulSoup/Scrapy (FALLBACK)**
- Direct HTML parsing of github.com pages
- Useful for trending page data, explore topics
- Risk of IP blocking and HTML structure changes
- Must respect robots.txt
- Higher maintenance burden

---

## 2. GitHub Terms of Service Summary

### Acceptable Use Policy (Key Points)
- Scraping is defined as extracting data via automated processes (bots, webcrawlers)
- API data collection is governed separately under API Terms (Section H of ToS)
- **ALLOWED**: Researchers may scrape public, non-personal info for research (open access publications)
- **ALLOWED**: Archivists may scrape public data for archival purposes
- **PROHIBITED**: Scraping for spamming, selling personal info to recruiters/headhunters/job boards
- **PROHIBITED**: Excessive automated bulk activity that burdens the service
- All scraped data use must comply with GitHub Privacy Statement
- Personal information misuse is explicitly prohibited

### Rate Limits Summary
| Auth Type | REST API | Search API | GraphQL |
|---|---|---|---|
| Unauthenticated | 60 req/hr | 10 req/min | N/A |
| Personal Access Token | 5,000 req/hr | 30 req/min | 5,000 pts/hr |
| GitHub App | 5,000-15,000 req/hr | 30 req/min | 5,000 pts/hr |
| GITHUB_TOKEN (Actions) | 1,000 req/hr | 30 req/min | 1,000 pts/hr |

### Best Practices for Compliance
1. Always authenticate requests (higher limits + accountability)
2. Implement exponential backoff on 429/403 responses
3. Cache responses aggressively (ETags, conditional requests)
4. Only collect public, non-personal data
5. Do not resell user personal information
6. Respect rate limit headers: X-RateLimit-Remaining, X-RateLimit-Reset
7. Use conditional requests (If-None-Match) to reduce unnecessary API calls

---

## 3. Target Search Queries for AI + Finance + Crypto

### Primary Queries (Repository Search)
```
# AI + Finance
q=artificial+intelligence+finance+sort=stars&order=desc
q=machine+learning+trading+topic:finance&sort=stars
q=AI+fintech+topic:machine-learning&sort=updated

# AI + Crypto
q=AI+cryptocurrency+topic:blockchain&sort=stars
q=machine+learning+crypto+trading&sort=stars
q=deep+learning+defi&sort=stars

# Quant / DeFi
q=quantitative+trading+topic:python&sort=stars
q=defi+protocol+topic:ethereum&sort=stars
q=algorithmic+trading+crypto&sort=stars

# Emerging Signals
q=LLM+finance+topic:large-language-models&sort=updated
q=AI+agent+trading+topic:autonomous&sort=updated
q=transformer+financial+prediction&sort=stars
```

### Topic-Based Searches
```
topic:artificial-intelligence+topic:finance
topic:cryptocurrency+topic:machine-learning
topic:defi+topic:python
topic:quantitative-finance+topic:deep-learning
topic:algorithmic-trading+topic:neural-network
```

### Activity-Based Queries (Trend Detection)
```
# Recently active repos with high growth
q=AI+finance+pushed:>2026-01-01+stars:>100&sort=updated
q=crypto+trading+bot+created:>2025-06-01&sort=stars
q=defi+analytics+pushed:>2025-09-01+stars:>50&sort=updated
```

---

## 4. Data Analysis Techniques

### Trend Detection
- **Star velocity**: Track stars/week over rolling 30-day windows
- **Fork acceleration**: Rising fork rate indicates adoption
- **Commit frequency**: Active development signals project health
- **Topic clustering**: Group repos by shared topics to find emerging categories

### Sentiment Analysis
- Parse README files for project maturity indicators
- Analyze issue/PR sentiment for community health
- Track contributor growth rate

### Tech Stack Clustering
- Group repos by primary language + topics
- Identify tech stack convergence patterns
- Map dependency graphs for ecosystem analysis

---

## 5. Investment Strategy Methodology

### Signal Scoring Framework
1. **Momentum Score** (0-100): Star velocity + fork acceleration + commit frequency
2. **Quality Score** (0-100): License presence + README completeness + CI/CD + test coverage
3. **Community Score** (0-100): Contributor count + issue response time + PR merge rate
4. **Innovation Score** (0-100): Topic novelty + tech stack uniqueness + cross-domain relevance

### Backtesting Approach
- Correlate historical GitHub signals with crypto/AI stock performance
- Use lagged variables (GitHub signal at T-30d vs price at T)
- Compare against baseline buy-and-hold strategy
- Track precision/recall of signal predictions

---

## 6. Architecture Decision: Recommended Stack

| Component | Choice | Rationale |
|---|---|---|
| Primary Data Source | GitHub REST API (PyGithub) | Best balance of ease + coverage |
| Deep Data Source | GitHub GraphQL API | For README content, commit details |
| Fallback Scraping | BeautifulSoup + requests | Trending pages, explore data |
| Database | SQLite (dev) / PostgreSQL (prod) | Lightweight start, scalable migration |
| Analysis Engine | pandas + scikit-learn + NLTK | Proven Python data science stack |
| Dashboard | Streamlit | Rapid prototyping, live data display |
| Deployment | Docker + docker-compose | Reproducible environments |

---

## Sources
1. GitHub REST API Search Docs: https://docs.github.com/en/rest/search/search
2. GitHub Rate Limits: https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
3. GitHub Acceptable Use Policies: https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies
4. GitHub Corporate ToS (Scraping Section): https://www.dlt.com/sites/default/files/GitHub%20Corporate%20Terms%20of%20Service.pdf
5. PyGithub Library: https://github.com/PyGithub/PyGithub

## Confidence Level: 8/10

## Known Gaps
1. Specific implementation details for metacognitive optimization (A/B testing scraper filters)
2. Real-time monitoring dashboard integration patterns
3. Historical correlation data between GitHub signals and asset prices
4. GraphQL cost calculation specifics for complex nested queries
