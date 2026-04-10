# Bridigix Engine — FINAL PRODUCTION SPEC v4
### Zero ambiguity. Built for one-shot AI execution.

---

## WHAT THIS IS

A cold email outreach system for a recruitment agency. It:
1. Scrapes job boards for companies actively hiring
2. Finds the founder or HR manager's name + email
3. Personalizes an email for each company using AI
4. Sends emails across rotating mailboxes via Brevo SMTP
5. Follows up automatically on Day 2, Day 4, Day 8
6. Tracks opens and replies
7. Shows a live dashboard and inbox UI

---

## MASTER EXECUTION FLOW

This is the exact order everything runs. Nothing runs out of order. Ever.

```
USER opens http://localhost:8000
USER fills campaign filter form + email template
USER clicks "Launch Campaign"
  │
  ▼
POST /campaigns
  → Validates input
  → Creates campaign row in DB (status = "scraping")
  → Returns { campaign_id } immediately to browser
  → Starts BackgroundTask: run_campaign_pipeline(campaign_id)
  │
  ▼
STAGE 1: SCRAPE (run_campaign_pipeline step 1)
  → scraper_manager.run_all_scrapers(campaign_filters)
     → Load scraped_domains set from DB into memory
     → Load contacted_emails set from DB into memory
     → Run each scraper one at a time (NOT parallel — avoids blocks)
        Order: wellfound → yc_jobs → hacker_news → remote_ok →
               we_work_remotely → product_hunt → google_jobs →
               indeed → glassdoor → career_pages
     → Each scraper returns list of company dicts
     → After each scraper: deduplicate + filter against blocklists
     → Save passing companies to DB
     → Log domains to scraped_domains table
  → Update campaign.status = "enriching"
  │
  ▼
STAGE 2: FIND NAMES (run_campaign_pipeline step 2)
  → For each company saved in Stage 1:
     → google_name_finder.find_name(company)
     → Save result to leads table
     → If no name found: still create lead row, first_name = None
  → Update campaign.status = "verifying"
  │
  ▼
STAGE 3: VERIFY EMAILS (run_campaign_pipeline step 3)
  → For each lead:
     → permutator.generate(first_name, last_name, domain) → list of candidate emails
     → smtp_verifier.verify_best(email_list) → returns best email + confidence
     → If confidence == "invalid": update lead.status = "unverifiable", skip
     → If confidence is anything else: save verified_email to lead
  → Update campaign.status = "personalizing"
  │
  ▼
STAGE 4: PERSONALIZE (run_campaign_pipeline step 4)
  → For each lead with a valid email:
     → about_scraper.fetch(company.website) → about_us_text
     → ai_personalizer.generate(lead, company, template) → subject + body
     → Save to lead.personalized_subject, lead.personalized_body
     → If AI fails: use fallback template (never block)
  → Update campaign.status = "sending"
  │
  ▼
STAGE 5: SEND (run_campaign_pipeline step 5)
  → Process leads in batches of 10
  → For each lead in batch:
     → Check mailbox_manager.get_available_mailbox()
     → If None: log "daily limit reached", stop sending, update campaign.status = "paused_limit"
     → email_sender.send(lead_id, sequence_step=0)
     → Insert into contacted_log
     → Sleep SCRAPE_DELAY_SECONDS between sends
  → After batch: check if all leads sent → update campaign.status = "complete"
  │
  ▼
ONGOING (run by n8n on schedule, NOT part of campaign pipeline):
  → Every 2 hours: followup_scheduler.check_and_send_followups()
  → Every 1 hour: tracker.check_replies()
  → Every day 8am: reminder to fill new campaign
  → Every day 6pm: EOD stats email
```

---

## FILE STRUCTURE

```
bridigix-engine/
├── .env
├── .env.example
├── .gitignore
├── requirements.txt
├── config.py
├── bridigix.db                    # Auto-created by database/db.py
│
├── database/
│   └── db.py
│
├── scrapers/
│   ├── __init__.py
│   ├── scraper_manager.py
│   ├── base_scraper.py            # Shared retry + delay logic all scrapers inherit
│   ├── wellfound.py
│   ├── we_work_remotely.py
│   ├── remote_ok.py
│   ├── hacker_news_hiring.py
│   ├── product_hunt.py
│   ├── yc_jobs.py
│   ├── career_pages.py
│   ├── google_jobs.py
│   ├── glassdoor.py
│   ├── indeed.py
│   └── google_name_finder.py
│
├── email_tools/
│   ├── __init__.py
│   ├── permutator.py
│   └── smtp_verifier.py
│
├── personalization/
│   ├── __init__.py
│   ├── about_scraper.py
│   └── ai_personalizer.py
│
├── outreach/
│   ├── __init__.py
│   ├── mailbox_manager.py
│   ├── email_sender.py
│   ├── followup_scheduler.py
│   └── templates.py
│
├── tracking/
│   ├── __init__.py
│   └── tracker.py
│
├── output/
│   ├── __init__.py
│   ├── csv_writer.py
│   └── sheets.py
│
├── logs/                          # Auto-created on first run
│   └── bridigix.log
│
├── frontend/
│   ├── index.html
│   ├── dashboard.html
│   ├── inbox.html
│   └── static/
│       ├── style.css
│       └── app.js
│
└── main.py
```

---

## LOGGING SETUP (applies to every module)

```python
# At the top of every single Python file, add this exact setup:
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s | %(name)s | %(levelname)s | %(message)s',
    handlers=[
        logging.FileHandler('logs/bridigix.log'),   # writes to file
        logging.StreamHandler()                      # also prints to terminal
    ]
)
logger = logging.getLogger(__name__)

# Usage in every function:
logger.info("Starting Wellfound scrape with filters: %s", filters)
logger.warning("Wellfound returned 0 results for filter: %s", filter_value)
logger.error("SMTP connection failed for %s: %s", email, str(e))
```

Create `logs/` directory on startup in main.py:
```python
import os
os.makedirs('logs', exist_ok=True)
```

---

## RETRY + FAILURE RULES (apply universally)

### Scraper retry rules:
```
Each scraper wraps its main function in retry logic:

Attempt 1: normal request
If blocked (403, 429, captcha redirect, empty results):
  Wait 10 seconds
Attempt 2: retry with different user agent
If blocked again:
  Wait 30 seconds
Attempt 3: retry with headless=False (show browser window)
If blocked again:
  Log: "Scraper {name} blocked after 3 attempts. Skipping."
  Return [] (empty list, don't crash)
  Campaign continues with results from other scrapers

Timeout per page load: 30 seconds
If timeout: count as blocked, apply retry logic above

User agents to rotate (define this list in base_scraper.py):
  "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0 Safari/537.36"
  "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 Chrome/119.0.0.0 Safari/537.36"
  "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 Chrome/118.0.0.0 Safari/537.36"
Use random.choice(USER_AGENTS) on each request
```

### SMTP send retry rules:
```
Attempt 1: send via current mailbox
If SMTPAuthenticationError:
  Log: "Auth failed for {mailbox}. Trying next mailbox."
  Get next available mailbox
  Attempt 2: send via new mailbox
If SMTPRecipientsRefused:
  Do NOT retry (email is invalid)
  Mark lead.status = "bounced"
  Return False
If connection timeout or SMTPServerDisconnected:
  Wait 5 seconds
  Attempt 2: retry same mailbox once
  If fails again: skip this lead, log error, move to next lead
If all mailboxes exhausted:
  Log: "Daily limit hit. Stopping sends."
  Update campaign.status = "paused_limit"
  Return False
```

### AI personalization retry rules:
```
Attempt 1: call Claude API
If API timeout (set timeout=30s on the request):
  Wait 3 seconds
  Attempt 2: retry once
If API returns invalid JSON:
  Try to extract JSON from response text using regex
  If still fails: use fallback template
If anthropic.APIError or any exception:
  Use fallback template immediately (no retry)
  Log the error
  Continue — never block the campaign for AI failure

Fallback template:
  subject = "Quick question about hiring at {company_name}"
  body = replace {personalized_line} in template with:
    "Came across {company_name}'s {open_role} opening and wanted to reach out."
```

### Email verification retry rules:
```
SMTP connection attempt:
  Timeout: 10 seconds per connection attempt
  If connection refused on port 25: try port 587 once
  If both fail: return "unknown" (do not retry further)

DNS lookup:
  If dns.resolver.NXDOMAIN: return "invalid" immediately
  If dns.resolver.NoAnswer: return "unknown"
  If dns.resolver.Timeout: retry once after 2s, then return "unknown"
```

---

## .env FILE

```bash
# BREVO SMTP — sign up free at brevo.com
# SMTP & API tab → copy credentials
BREVO_SMTP_HOST=smtp-relay.brevo.com
BREVO_SMTP_PORT=587

# One Brevo account per mailbox (or share accounts, max 300/day per account)
MAILBOX_1_FROM=bridigix.recruitment@gmail.com
MAILBOX_1_LOGIN=YOUR_BREVO_LOGIN_EMAIL
MAILBOX_1_PASSWORD=YOUR_BREVO_SMTP_KEY

MAILBOX_2_FROM=bridigix.hiring@gmail.com
MAILBOX_2_LOGIN=YOUR_BREVO_LOGIN_EMAIL_2
MAILBOX_2_PASSWORD=YOUR_BREVO_SMTP_KEY_2

MAILBOX_3_FROM=bridigix@gmail.com
MAILBOX_3_LOGIN=YOUR_BREVO_LOGIN_EMAIL_3
MAILBOX_3_PASSWORD=YOUR_BREVO_SMTP_KEY_3

MAILBOX_4_FROM=teambridigix@gmail.com
MAILBOX_4_LOGIN=YOUR_BREVO_LOGIN_EMAIL_4
MAILBOX_4_PASSWORD=YOUR_BREVO_SMTP_KEY_4

MAILBOX_5_FROM=recruitmentbridigix@gmail.com
MAILBOX_5_LOGIN=YOUR_BREVO_LOGIN_EMAIL_4
MAILBOX_5_PASSWORD=YOUR_BREVO_SMTP_KEY_4

# FOR IMAP REPLY DETECTION ONLY (reading incoming replies in Gmail)
# Requires Gmail App Password — see setup instructions
MAILBOX_1_IMAP_PASSWORD=YOUR_GMAIL_APP_PASSWORD
MAILBOX_2_IMAP_PASSWORD=YOUR_GMAIL_APP_PASSWORD
MAILBOX_3_IMAP_PASSWORD=YOUR_GMAIL_APP_PASSWORD
MAILBOX_4_IMAP_PASSWORD=YOUR_GMAIL_APP_PASSWORD
MAILBOX_5_IMAP_PASSWORD=YOUR_GMAIL_APP_PASSWORD

# AI PERSONALIZATION
ANTHROPIC_API_KEY=your_anthropic_api_key

# TRACKING SERVER (pixel open tracking)
TRACKING_BASE_URL=http://localhost:8000

# GOOGLE SHEETS (optional — leave blank to skip)
GOOGLE_SHEET_ID=
GOOGLE_CREDS_PATH=./google_creds.json

# SYSTEM SETTINGS
DAILY_LIMIT_PER_MAILBOX=50
FOLLOWUP_DAYS=2,4,8
SCRAPE_DELAY_SECONDS=2
SEND_BATCH_SIZE=10
YOUR_NAME=Hareem
```

---

## DATABASE SCHEMA — database/db.py

```sql
CREATE TABLE IF NOT EXISTS campaigns (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  industries TEXT,
  min_employees INTEGER,
  max_employees INTEGER,
  stages TEXT,
  hiring_roles TEXT,
  locations TEXT,
  posted_within_days INTEGER DEFAULT 7,
  contact_target TEXT DEFAULT 'founder',
  exclude_keywords TEXT,
  funding_recent INTEGER DEFAULT 0,
  email_template TEXT,
  status TEXT DEFAULT 'scraping',
  -- status values: scraping | enriching | verifying | personalizing |
  --                sending | paused_limit | complete | error
  total_scraped INTEGER DEFAULT 0,
  total_verified INTEGER DEFAULT 0,
  total_sent INTEGER DEFAULT 0,
  error_message TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS companies (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  campaign_id INTEGER REFERENCES campaigns(id),
  name TEXT NOT NULL,
  website TEXT,
  domain TEXT,
  employee_count INTEGER,
  industry TEXT,
  stage TEXT,
  location TEXT,
  description TEXT,
  about_us_text TEXT,
  source TEXT,
  open_roles TEXT,       -- JSON string: '["Backend Engineer", "Growth Lead"]'
  job_post_links TEXT,   -- JSON string: '["https://..."]'
  scraped_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS leads (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  company_id INTEGER REFERENCES companies(id),
  campaign_id INTEGER REFERENCES campaigns(id),
  first_name TEXT,
  last_name TEXT,
  full_name TEXT,
  title TEXT,
  linkedin_url TEXT,
  verified_email TEXT,
  email_confidence TEXT,
  -- confidence values: valid | catch-all | google_high_confidence |
  --                    google_medium_confidence | google_low_confidence |
  --                    google_workspace | unknown | invalid | unverifiable
  personalized_subject TEXT,
  personalized_body TEXT,
  status TEXT DEFAULT 'pending',
  -- status values: pending | sent | opened | replied | bounced |
  --                opted_out | sequence_complete | unverifiable
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS email_events (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  lead_id INTEGER REFERENCES leads(id),
  event_type TEXT NOT NULL,
  -- event_type values: sent | opened | replied | bounced
  sequence_step INTEGER DEFAULT 0,
  -- 0=initial 1=day2 2=day4 3=day8
  mailbox_from TEXT,
  subject TEXT,
  body TEXT,
  message_id TEXT UNIQUE,
  tracking_pixel_id TEXT UNIQUE,
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS replies (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  lead_id INTEGER REFERENCES leads(id),
  from_email TEXT,
  from_name TEXT,
  subject TEXT,
  body TEXT,
  received_at TIMESTAMP,
  read INTEGER DEFAULT 0,         -- 0=unread, 1=read
  replied_by_you INTEGER DEFAULT 0,
  your_reply_text TEXT,
  your_reply_sent_at TIMESTAMP
);

CREATE TABLE IF NOT EXISTS mailbox_usage (
  mailbox_from TEXT NOT NULL,
  date TEXT NOT NULL,             -- format: "2026-04-05"
  emails_sent INTEGER DEFAULT 0,
  PRIMARY KEY (mailbox_from, date)
);

CREATE TABLE IF NOT EXISTS verification_cache (
  email TEXT PRIMARY KEY,
  result TEXT NOT NULL,
  verified_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS scraped_domains (
  domain TEXT PRIMARY KEY,
  company_name TEXT,
  campaign_id INTEGER,
  first_scraped_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS contacted_log (
  email TEXT PRIMARY KEY,
  company_domain TEXT,
  company_name TEXT,
  campaign_id INTEGER,
  first_contacted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

```python
def init_db():
    import sqlite3, os
    os.makedirs('logs', exist_ok=True)
    conn = sqlite3.connect('bridigix.db')
    conn.row_factory = sqlite3.Row
    cursor = conn.cursor()
    cursor.executescript(SCHEMA_SQL)  # paste all CREATE TABLE statements above
    conn.commit()
    conn.close()
    print("Database initialised successfully.")

if __name__ == "__main__":
    init_db()
```

---

## config.py

```python
from dotenv import load_dotenv
import os

load_dotenv()

def get_mailboxes():
    """Auto-detect all MAILBOX_N_FROM entries in .env"""
    mailboxes = []
    i = 1
    while True:
        from_addr = os.getenv(f"MAILBOX_{i}_FROM")
        if not from_addr:
            break
        mailboxes.append({
            "from": from_addr,
            "login": os.getenv(f"MAILBOX_{i}_LOGIN"),
            "password": os.getenv(f"MAILBOX_{i}_PASSWORD"),
            "imap_password": os.getenv(f"MAILBOX_{i}_IMAP_PASSWORD"),
        })
        i += 1
    return mailboxes

MAILBOXES = get_mailboxes()
BREVO_SMTP_HOST = os.getenv("BREVO_SMTP_HOST", "smtp-relay.brevo.com")
BREVO_SMTP_PORT = int(os.getenv("BREVO_SMTP_PORT", 587))
ANTHROPIC_API_KEY = os.getenv("ANTHROPIC_API_KEY")
TRACKING_BASE_URL = os.getenv("TRACKING_BASE_URL", "http://localhost:8000")
DAILY_LIMIT_PER_MAILBOX = int(os.getenv("DAILY_LIMIT_PER_MAILBOX", 50))
FOLLOWUP_DAYS = [int(d) for d in os.getenv("FOLLOWUP_DAYS", "2,4,8").split(",")]
SCRAPE_DELAY_SECONDS = float(os.getenv("SCRAPE_DELAY_SECONDS", 2))
SEND_BATCH_SIZE = int(os.getenv("SEND_BATCH_SIZE", 10))
YOUR_NAME = os.getenv("YOUR_NAME", "Hareem")
GOOGLE_SHEET_ID = os.getenv("GOOGLE_SHEET_ID", "")
GOOGLE_CREDS_PATH = os.getenv("GOOGLE_CREDS_PATH", "./google_creds.json")

USER_AGENTS = [
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0 Safari/537.36",
    "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 Chrome/119.0.0.0 Safari/537.36",
    "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 Chrome/118.0.0.0 Safari/537.36",
]
```

---

## API REQUEST/RESPONSE CONTRACTS

### POST /campaigns
Request body (JSON):
```json
{
  "industries": ["SaaS", "Fintech"],
  "min_employees": 10,
  "max_employees": 200,
  "stages": ["seed", "series_a"],
  "hiring_roles": ["backend engineer", "full stack"],
  "locations": ["US", "Canada"],
  "posted_within_days": 7,
  "contact_target": "founder",
  "exclude_keywords": ["agency", "outsourcing"],
  "funding_recent": true,
  "email_template": "Hi {first_name},\n\n{personalized_line}\n\nWe help..."
}
```
Response (200):
```json
{ "campaign_id": 1, "status": "scraping" }
```
Response (422): Pydantic validation error if any required field is missing or wrong type.

---

### GET /campaigns/{id}/status
Response (200):
```json
{
  "campaign_id": 1,
  "status": "sending",
  "total_scraped": 142,
  "total_verified": 98,
  "total_sent": 47,
  "error_message": null,
  "created_at": "2026-04-05T08:30:00"
}
```

---

### GET /stats
Response (200):
```json
{
  "emails_sent_today": 247,
  "emails_sent_this_month": 4820,
  "daily_capacity_remaining": 3,
  "open_rate_today": "34.2%",
  "open_rate_overall": "31.1%",
  "reply_rate_overall": "7.4%",
  "replied_today": 3,
  "bounced_today": 5,
  "leads_pending": 140,
  "leads_in_sequence": 1840,
  "leads_replied": 128,
  "leads_sequence_complete": 340,
  "total_scraped_domains": 2840,
  "total_contacted_emails": 4820,
  "mailboxes": [
    {
      "from": "bridigix.recruitment@gmail.com",
      "sent_today": 50,
      "limit": 50,
      "remaining": 0,
      "status": "full"
    }
  ]
}
```

---

### GET /replies
Query params: ?read=false&limit=50&offset=0
Response (200):
```json
{
  "replies": [
    {
      "id": 1,
      "lead_id": 42,
      "from_email": "mike@finflow.co",
      "from_name": "Mike Chen",
      "subject": "Re: Quick question about hiring at Finflow",
      "body": "Hey this is interesting...",
      "received_at": "2026-04-05T12:42:00",
      "read": false,
      "replied_by_you": false,
      "company_name": "Finflow",
      "contact_title": "Co-Founder & CEO"
    }
  ],
  "total_unread": 3
}
```

---

### POST /replies/{id}/respond
Request body (JSON):
```json
{
  "reply_text": "Hi Mike, great to hear from you...",
  "from_mailbox": "bridigix.recruitment@gmail.com"
}
```
Response (200):
```json
{ "success": true, "sent_at": "2026-04-05T13:10:00" }
```
Response (400): `{ "error": "Mailbox not found or at daily limit" }`
Response (404): `{ "error": "Reply not found" }`

---

### GET /export/csv/{campaign_id}
Response: CSV file download
Headers:
```
Content-Type: text/csv
Content-Disposition: attachment; filename="bridigix_campaign_{id}_{date}.csv"
```
Columns:
```
company_name, website, domain, employee_count, industry, stage, location,
open_roles, job_post_links, contact_name, contact_title, contact_linkedin,
verified_email, email_confidence, status, sent_at, opened_at, replied_at
```

---

## base_scraper.py — Shared Logic All Scrapers Inherit

```python
import time, random, logging
from playwright.sync_api import sync_playwright
from config import USER_AGENTS

logger = logging.getLogger(__name__)

class BaseScraper:
    def __init__(self, name):
        self.name = name
        self.max_retries = 3
        self.retry_delays = [10, 30, 60]  # seconds between retries
    
    def get_random_ua(self):
        return random.choice(USER_AGENTS)
    
    def delay(self, base_seconds):
        # Randomise delay ±50% to look more human
        actual = base_seconds * random.uniform(0.5, 1.5)
        time.sleep(actual)
    
    def get_playwright_page(self, playwright, headless=True):
        browser = playwright.chromium.launch(headless=headless)
        context = browser.new_context(
            user_agent=self.get_random_ua(),
            viewport={"width": 1280, "height": 800}
        )
        page = context.new_page()
        page.set_default_timeout(30000)  # 30 second timeout
        return browser, context, page
    
    def is_blocked(self, page):
        """Check if page is a block/captcha page"""
        url = page.url.lower()
        content = page.content().lower()
        blocked_signals = [
            "captcha", "blocked", "access denied",
            "verify you are human", "unusual traffic",
            "robot", "403", "login" in url and "callback" not in url
        ]
        return any(signal in content or signal in url for signal in blocked_signals)
    
    def scrape_with_retry(self, scrape_fn):
        """
        Wraps any scrape function with retry logic.
        scrape_fn must return a list of company dicts or raise an exception.
        """
        for attempt in range(self.max_retries):
            try:
                logger.info("%s scraper: attempt %d", self.name, attempt + 1)
                result = scrape_fn(attempt)
                if result is not None:
                    logger.info("%s scraper: returned %d results", self.name, len(result))
                    return result
            except Exception as e:
                logger.error("%s scraper attempt %d failed: %s", self.name, attempt + 1, str(e))
                if attempt < self.max_retries - 1:
                    wait = self.retry_delays[attempt]
                    logger.info("%s scraper: waiting %ds before retry", self.name, wait)
                    time.sleep(wait)
        
        logger.warning("%s scraper: all retries failed. Returning empty list.", self.name)
        return []
```

---

## SCRAPER MODULES

### scraper_manager.py

```python
def run_all_scrapers(campaign_id, campaign_filters):
    import sqlite3, json
    from database.db import get_db_conn
    
    # Load permanent deduplication sets into memory (fast O(1) lookup)
    conn = get_db_conn()
    scraped_domains_set = set(
        row['domain'] for row in conn.execute("SELECT domain FROM scraped_domains").fetchall()
    )
    contacted_emails_set = set(
        row['email'] for row in conn.execute("SELECT email FROM contacted_log").fetchall()
    )
    conn.close()
    
    logger.info("Loaded %d scraped domains, %d contacted emails into blocklists",
                len(scraped_domains_set), len(contacted_emails_set))
    
    # Run scrapers one at a time (not parallel — avoids rate limits)
    scrapers = [
        WellfoundScraper(),
        YCJobsScraper(),
        HackerNewsHiringScraper(),
        RemoteOKScraper(),
        WeWorkRemotelyScraper(),
        ProductHuntScraper(),
        GoogleJobsScraper(),
        IndeedScraper(),
        GlassdoorScraper(),
        CareerPagesScraper(),
    ]
    
    all_raw = []
    for scraper in scrapers:
        try:
            results = scraper.scrape(campaign_filters)
            all_raw.extend(results)
            logger.info("Collected %d results from %s", len(results), scraper.name)
        except Exception as e:
            logger.error("Scraper %s crashed: %s", scraper.name, str(e))
            continue  # always continue to next scraper
    
    # Deduplicate within this session by domain
    seen = {}
    for company in all_raw:
        domain = extract_root_domain(company.get('website', ''))
        if not domain:
            continue
        company['domain'] = domain
        if domain in seen:
            # Merge job links instead of discarding
            existing = seen[domain]
            existing['job_post_links'] = list(set(
                existing.get('job_post_links', []) + company.get('job_post_links', [])
            ))
        else:
            seen[domain] = company
    
    deduped = list(seen.values())
    
    # Filter against permanent blocklist
    fresh = []
    skipped = 0
    for company in deduped:
        if company['domain'] in scraped_domains_set:
            skipped += 1
            continue
        fresh.append(company)
    
    logger.info("After dedup: %d unique. Skipped %d from history. %d fresh.",
                len(deduped), skipped, len(fresh))
    
    # Apply campaign filters (size, stage, location, exclude keywords)
    filtered = apply_campaign_filters(fresh, campaign_filters)
    logger.info("%d companies passed campaign filters.", len(filtered))
    
    # Save to DB + log domains
    conn = get_db_conn()
    for company in filtered:
        try:
            cursor = conn.execute("""
                INSERT OR IGNORE INTO companies
                (campaign_id, name, website, domain, employee_count, industry,
                 stage, location, description, source, open_roles, job_post_links)
                VALUES (?,?,?,?,?,?,?,?,?,?,?,?)
            """, (campaign_id, company['name'], company.get('website'), company['domain'],
                  company.get('employee_count'), company.get('industry'), company.get('stage'),
                  company.get('location'), company.get('description'), company.get('source'),
                  json.dumps(company.get('open_roles', [])),
                  json.dumps(company.get('job_post_links', []))))
            
            conn.execute("""
                INSERT OR IGNORE INTO scraped_domains (domain, company_name, campaign_id)
                VALUES (?,?,?)
            """, (company['domain'], company['name'], campaign_id))
        except Exception as e:
            logger.error("Failed to save company %s: %s", company.get('name'), str(e))
    
    conn.commit()
    conn.close()
    
    return filtered


def extract_root_domain(url):
    """Extract root domain from any URL"""
    import re
    if not url:
        return None
    url = url.lower().strip()
    url = re.sub(r'^https?://', '', url)
    url = re.sub(r'^www\.', '', url)
    domain = url.split('/')[0].split('?')[0].strip()
    return domain if domain else None


def apply_campaign_filters(companies, filters):
    result = []
    exclude = [k.lower() for k in filters.get('exclude_keywords', [])]
    for c in companies:
        # Size filter
        size = c.get('employee_count')
        if size:
            if size < filters.get('min_employees', 0):
                continue
            if size > filters.get('max_employees', 99999):
                continue
        # Stage filter
        if filters.get('stages') and c.get('stage'):
            if c['stage'].lower() not in [s.lower() for s in filters['stages']]:
                continue
        # Location filter
        if filters.get('locations') and c.get('location'):
            if not any(loc.lower() in c['location'].lower() for loc in filters['locations']):
                continue
        # Exclude keywords
        name_desc = (c.get('name', '') + ' ' + c.get('description', '')).lower()
        if any(kw in name_desc for kw in exclude):
            continue
        result.append(c)
    return result
```

---

### wellfound.py

```python
from scrapers.base_scraper import BaseScraper
from playwright.sync_api import sync_playwright
from bs4 import BeautifulSoup
import time, random, json

STAGE_MAP = {
    "seed": "seed", "series_a": "series-a", "series_b": "series-b",
    "pre_seed": "pre-seed"
}

class WellfoundScraper(BaseScraper):
    def __init__(self):
        super().__init__("Wellfound")
    
    def scrape(self, filters):
        return self.scrape_with_retry(lambda attempt: self._scrape(filters, attempt))
    
    def _scrape(self, filters, attempt):
        results = []
        with sync_playwright() as p:
            browser, ctx, page = self.get_playwright_page(p, headless=(attempt < 2))
            try:
                # Build URL with filters
                stage_param = "&".join([
                    f"filter_stage[]={STAGE_MAP.get(s, s)}"
                    for s in filters.get('stages', [])
                ])
                url = f"https://wellfound.com/companies?{stage_param}"
                
                page.goto(url, wait_until="networkidle")
                self.delay(2)
                
                if self.is_blocked(page):
                    raise Exception("Blocked by Wellfound")
                
                # Scroll to load more results (up to 5 scrolls)
                for _ in range(5):
                    page.evaluate("window.scrollTo(0, document.body.scrollHeight)")
                    self.delay(2)
                
                soup = BeautifulSoup(page.content(), 'html.parser')
                company_cards = soup.find_all('div', {'data-test': 'StartupResult'})
                
                if not company_cards:
                    logger.warning("Wellfound: no company cards found in HTML")
                    return []
                
                for card in company_cards[:100]:  # max 100 per session
                    try:
                        name_el = card.find('h2')
                        name = name_el.get_text(strip=True) if name_el else None
                        if not name:
                            continue
                        
                        link_el = card.find('a', href=True)
                        profile_url = "https://wellfound.com" + link_el['href'] if link_el else None
                        
                        size_el = card.find(string=lambda t: t and 'employees' in t.lower())
                        employee_count = None
                        if size_el:
                            import re
                            nums = re.findall(r'\d+', size_el)
                            if nums:
                                employee_count = int(nums[0])
                        
                        desc_el = card.find('p')
                        description = desc_el.get_text(strip=True) if desc_el else None
                        
                        results.append({
                            'name': name,
                            'website': profile_url,
                            'employee_count': employee_count,
                            'description': description,
                            'source': 'wellfound',
                            'open_roles': [],
                            'job_post_links': [profile_url] if profile_url else [],
                        })
                        self.delay(0.5)
                    except Exception as e:
                        logger.warning("Wellfound: failed to parse one card: %s", str(e))
                        continue
            finally:
                browser.close()
        
        return results
```

---

### hacker_news_hiring.py

```python
import requests, json, re
from scrapers.base_scraper import BaseScraper

class HackerNewsHiringScraper(BaseScraper):
    def __init__(self):
        super().__init__("HackerNews")
    
    def scrape(self, filters):
        return self.scrape_with_retry(lambda attempt: self._scrape(filters))
    
    def _scrape(self, filters):
        # Step 1: Find latest "Who is Hiring" thread
        search_url = (
            "https://hn.algolia.com/api/v1/search"
            "?query=Ask+HN+Who+is+Hiring&tags=story&hitsPerPage=1"
        )
        resp = requests.get(search_url, timeout=15)
        resp.raise_for_status()
        hits = resp.json().get('hits', [])
        if not hits:
            logger.warning("HN: no hiring thread found")
            return []
        
        thread_id = hits[0]['objectID']
        logger.info("HN: found thread %s", thread_id)
        
        # Step 2: Fetch thread to get comment IDs
        thread_url = f"https://hacker-news.firebaseio.com/v0/item/{thread_id}.json"
        thread = requests.get(thread_url, timeout=15).json()
        comment_ids = thread.get('kids', [])[:200]  # top 200 comments
        
        results = []
        roles_lower = [r.lower() for r in filters.get('hiring_roles', [])]
        locs_lower = [l.lower() for l in filters.get('locations', [])]
        
        for comment_id in comment_ids:
            try:
                comment_url = f"https://hacker-news.firebaseio.com/v0/item/{comment_id}.json"
                comment = requests.get(comment_url, timeout=10).json()
                text = comment.get('text', '')
                if not text:
                    continue
                
                # Clean HTML
                text_clean = re.sub('<[^>]+>', ' ', text).strip()
                text_lower = text_clean.lower()
                
                # Filter by role keywords
                if roles_lower and not any(r in text_lower for r in roles_lower):
                    continue
                
                # Filter by location
                if locs_lower and not any(l in text_lower for l in locs_lower):
                    if 'remote' not in text_lower:
                        continue
                
                # Extract company name (first word or first | section)
                first_line = text_clean.split('\n')[0]
                company_name = first_line.split('|')[0].split('-')[0].strip()[:60]
                
                # Extract URL
                urls = re.findall(r'https?://\S+', text_clean)
                website = urls[0].rstrip('.,)') if urls else None
                
                # Extract role mentions
                open_roles = [r for r in filters.get('hiring_roles', [])
                              if r.lower() in text_lower]
                
                if company_name:
                    results.append({
                        'name': company_name,
                        'website': website,
                        'description': text_clean[:300],
                        'source': 'hackernews',
                        'open_roles': open_roles,
                        'job_post_links': urls[:3],
                        'employee_count': None,
                        'stage': None,
                        'location': 'Remote' if 'remote' in text_lower else None,
                    })
            except Exception as e:
                logger.warning("HN: failed to parse comment %s: %s", comment_id, str(e))
                continue
        
        logger.info("HN: found %d matching companies", len(results))
        return results
```

---

### remote_ok.py

```python
import requests
from scrapers.base_scraper import BaseScraper

class RemoteOKScraper(BaseScraper):
    def __init__(self):
        super().__init__("RemoteOK")
    
    def scrape(self, filters):
        return self.scrape_with_retry(lambda attempt: self._scrape(filters))
    
    def _scrape(self, filters):
        # RemoteOK public JSON API
        headers = {"User-Agent": self.get_random_ua()}
        resp = requests.get("https://remoteok.com/api", headers=headers, timeout=20)
        resp.raise_for_status()
        
        jobs = resp.json()
        if not jobs or not isinstance(jobs, list):
            return []
        
        roles_lower = [r.lower() for r in filters.get('hiring_roles', [])]
        days_limit = filters.get('posted_within_days', 7)
        
        from datetime import datetime, timezone
        seen_companies = {}
        
        for job in jobs[1:]:  # first item is metadata
            try:
                if not isinstance(job, dict):
                    continue
                
                position = job.get('position', '').lower()
                tags = ' '.join(job.get('tags', [])).lower()
                
                if roles_lower and not any(r in position or r in tags for r in roles_lower):
                    continue
                
                # Date filter
                epoch = job.get('epoch')
                if epoch and days_limit:
                    job_date = datetime.fromtimestamp(epoch, tz=timezone.utc)
                    days_old = (datetime.now(timezone.utc) - job_date).days
                    if days_old > days_limit:
                        continue
                
                company = job.get('company', '')
                company_url = job.get('company_url', '')
                job_url = job.get('url', '')
                
                if company in seen_companies:
                    seen_companies[company]['job_post_links'].append(job_url)
                    seen_companies[company]['open_roles'].append(job.get('position', ''))
                else:
                    seen_companies[company] = {
                        'name': company,
                        'website': company_url,
                        'description': job.get('description', '')[:200],
                        'source': 'remoteok',
                        'open_roles': [job.get('position', '')],
                        'job_post_links': [job_url],
                        'employee_count': None,
                        'stage': None,
                        'location': 'Remote',
                    }
            except Exception as e:
                logger.warning("RemoteOK: failed to parse job: %s", str(e))
                continue
        
        return list(seen_companies.values())
```

---

### google_name_finder.py

```python
from googlesearch import search
import time, re, random
import logging

logger = logging.getLogger(__name__)

SEARCH_QUERIES = [
    '"{name}" founder site:linkedin.com',
    '"{name}" CEO site:linkedin.com',
    '"{name}" "co-founder" site:linkedin.com',
    '"{name}" "head of talent" OR "HR manager" site:linkedin.com',
    '"{name}" "talent acquisition" site:linkedin.com',
]

def find_name(company_name, contact_target="founder"):
    """
    Find founder/HR name from Google result titles without visiting LinkedIn.
    Returns dict: { first_name, last_name, full_name, title, linkedin_url }
    """
    for query_template in SEARCH_QUERIES:
        query = query_template.format(name=company_name)
        try:
            results = list(search(query, num_results=3, lang="en"))
            for url in results:
                # Extract name from URL path (linkedin.com/in/firstname-lastname)
                if 'linkedin.com/in/' in url:
                    slug = url.split('/in/')[1].split('/')[0].split('?')[0]
                    parts = slug.replace('-', ' ').split()
                    if len(parts) >= 2:
                        first_name = parts[0].capitalize()
                        last_name = parts[-1].capitalize()
                        full_name = f"{first_name} {last_name}"
                        logger.info("Found name for %s: %s", company_name, full_name)
                        return {
                            'first_name': first_name,
                            'last_name': last_name,
                            'full_name': full_name,
                            'title': None,
                            'linkedin_url': url,
                        }
            time.sleep(random.uniform(3, 5))
        except Exception as e:
            logger.warning("google_name_finder error for %s: %s", company_name, str(e))
            time.sleep(5)
            continue
    
    logger.info("No name found for %s", company_name)
    return {'first_name': None, 'last_name': None, 'full_name': None,
            'title': None, 'linkedin_url': None}
```

---

## EMAIL VERIFICATION — smtp_verifier.py

```python
import dns.resolver, socket, ssl, re, sqlite3, logging
from datetime import datetime

logger = logging.getLogger(__name__)

GOOGLE_MX_PATTERNS = ['google.com', 'googlemail.com']
CATCH_ALL_TEST_EMAIL = "zzzfake9x8y7z999test"

def verify_best(email_list, db_conn):
    """
    Try each email in list. Return first valid one.
    email_list: ordered list of candidate emails to try
    db_conn: sqlite3 connection for cache
    """
    best_catchall = None
    
    for email in email_list:
        result = verify_single(email, db_conn)
        if result == "valid":
            return email, "valid"
        elif result in ("catch-all", "google_high_confidence", "google_medium_confidence"):
            if not best_catchall:
                best_catchall = (email, result)
        elif result == "invalid":
            continue  # try next format
    
    if best_catchall:
        return best_catchall
    return None, "unverifiable"


def verify_single(email, db_conn):
    """Verify one email through 4-tier system. Check cache first."""
    # Cache check
    cached = db_conn.execute(
        "SELECT result FROM verification_cache WHERE email=?", (email,)
    ).fetchone()
    if cached:
        return cached['result']
    
    domain = email.split('@')[1]
    result = _run_verification(email, domain)
    
    # Cache the result
    db_conn.execute(
        "INSERT OR REPLACE INTO verification_cache (email, result, verified_at) VALUES (?,?,?)",
        (email, result, datetime.utcnow().isoformat())
    )
    db_conn.commit()
    return result


def _run_verification(email, domain):
    # TIER 1: MX lookup
    try:
        mx_records = dns.resolver.resolve(domain, 'MX')
        mx_host = str(mx_records[0].exchange).lower()
    except dns.resolver.NXDOMAIN:
        return "invalid"
    except (dns.resolver.NoAnswer, dns.resolver.Timeout):
        return "unknown"
    except Exception as e:
        logger.warning("MX lookup failed for %s: %s", domain, str(e))
        return "unknown"
    
    # Check if Google-hosted
    if any(g in mx_host for g in GOOGLE_MX_PATTERNS):
        return _google_domain_score(email, domain)
    
    # TIER 2: SMTP probe
    return _smtp_probe(email, domain, mx_host)


def _smtp_probe(email, domain, mx_host):
    for port in [25, 587]:
        try:
            with socket.create_connection((mx_host, port), timeout=10) as sock:
                # Read banner
                banner = sock.recv(1024).decode(errors='ignore')
                if not banner.startswith('220'):
                    continue
                
                def send_cmd(cmd):
                    sock.sendall((cmd + '\r\n').encode())
                    return sock.recv(1024).decode(errors='ignore')
                
                send_cmd("EHLO mail.google.com")
                send_cmd("MAIL FROM:<verify@gmail.com>")
                resp = send_cmd(f"RCPT TO:<{email}>")
                
                if resp.startswith('250'):
                    # TIER 2b: catch-all check
                    fake_email = f"{CATCH_ALL_TEST_EMAIL}@{domain}"
                    catch_resp = send_cmd(f"RCPT TO:<{fake_email}>")
                    send_cmd("QUIT")
                    if catch_resp.startswith('250'):
                        return "catch-all"
                    return "valid"
                elif resp[:3] in ('550', '551', '552', '553', '554'):
                    send_cmd("QUIT")
                    return "invalid"
                else:
                    send_cmd("QUIT")
                    return "unknown"
        except (socket.timeout, ConnectionRefusedError):
            continue
        except Exception as e:
            logger.warning("SMTP probe failed for %s: %s", email, str(e))
            continue
    
    return "unknown"


def _google_domain_score(email, domain):
    """Score confidence for Google Workspace domains."""
    score = 0
    # Base score for having a real MX record
    score += 20
    # Additional signals would be passed in from lead context
    # For now return medium confidence as default for Google domains
    # Full scoring happens in the pipeline with lead context
    if score >= 70:
        return "google_high_confidence"
    elif score >= 40:
        return "google_medium_confidence"
    return "google_low_confidence"
```

---

## AI PERSONALIZATION — ai_personalizer.py

```python
import anthropic, json, logging, time
from config import ANTHROPIC_API_KEY, YOUR_NAME

logger = logging.getLogger(__name__)
client = anthropic.Anthropic(api_key=ANTHROPIC_API_KEY) if ANTHROPIC_API_KEY else None

# Rate limiting: max 10 requests per minute
_last_call_time = 0
_MIN_INTERVAL = 6  # seconds between calls

def generate(lead, company, template):
    """
    Generate personalized subject + body for one lead.
    Always returns (subject, body) — falls back gracefully on any error.
    """
    global _last_call_time
    
    first_name = lead.get('first_name') or 'there'
    company_name = company.get('name', 'your company')
    open_roles = json.loads(company.get('open_roles') or '[]')
    open_role = open_roles[0] if open_roles else 'engineering'
    about_us = company.get('about_us_text') or company.get('description') or ''
    
    if not client:
        logger.warning("No Anthropic API key — using fallback template")
        return _fallback(first_name, company_name, open_role, template)
    
    # Rate limiting
    elapsed = time.time() - _last_call_time
    if elapsed < _MIN_INTERVAL:
        time.sleep(_MIN_INTERVAL - elapsed)
    
    system_prompt = """You are a cold email copywriter for Bridigix, a recruitment agency.
Generate a personalized opening line and subject for a cold email.

Rules:
- ONE line (max 2 sentences) referencing something SPECIFIC from About Us
- Sound human. Not corporate. Not sycophantic.
- Never use: innovative, exciting, passionate, thrilled, impressive, cutting-edge
- If About Us is vague: reference the specific role they're hiring for
- Output ONLY valid JSON. No preamble. No markdown.
Format: {"personalized_line": "...", "subject": "..."}
Subject: max 8 words."""

    user_msg = f"""Company: {company_name}
About Us: {about_us[:600]}
Hiring for: {open_role}
Contact first name: {first_name}"""

    for attempt in range(2):
        try:
            _last_call_time = time.time()
            response = client.messages.create(
                model="claude-haiku-4-5-20251001",
                max_tokens=200,
                system=system_prompt,
                messages=[{"role": "user", "content": user_msg}]
            )
            raw = response.content[0].text.strip()
            
            # Strip markdown fences if present
            raw = raw.replace('```json', '').replace('```', '').strip()
            parsed = json.loads(raw)
            
            personalized_line = parsed.get('personalized_line', '')
            subject = parsed.get('subject', '')
            
            if not personalized_line or not subject:
                raise ValueError("Empty fields in response")
            
            # Build final body by substituting into template
            body = template.replace('{first_name}', first_name)
            body = body.replace('{company_name}', company_name)
            body = body.replace('{open_role}', open_role)
            body = body.replace('{personalized_line}', personalized_line)
            body = body.replace('{your_name}', YOUR_NAME)
            
            return subject, body
        
        except json.JSONDecodeError:
            logger.warning("AI returned invalid JSON on attempt %d: %s", attempt + 1, raw[:100])
            if attempt == 0:
                time.sleep(3)
                continue
        except Exception as e:
            logger.error("AI personalization error: %s", str(e))
            break
    
    return _fallback(first_name, company_name, open_role, template)


def _fallback(first_name, company_name, open_role, template):
    """Fallback when AI is unavailable."""
    personalized_line = (
        f"Came across {company_name}'s {open_role} opening and wanted to reach out."
    )
    subject = f"Quick question about hiring at {company_name}"
    body = template.replace('{first_name}', first_name)
    body = body.replace('{company_name}', company_name)
    body = body.replace('{open_role}', open_role)
    body = body.replace('{personalized_line}', personalized_line)
    body = body.replace('{your_name}', YOUR_NAME)
    return subject, body
```

---

## CAMPAIGN PIPELINE — main.py (background task)

```python
async def run_campaign_pipeline(campaign_id: int, filters: dict, template: str):
    """
    This runs as a FastAPI BackgroundTask.
    Updates campaign.status at each stage so the frontend can track progress.
    Never raises unhandled exceptions — always logs and continues or marks error.
    """
    conn = get_db_conn()
    
    def update_status(status, **kwargs):
        sets = ["status=?", "updated_at=CURRENT_TIMESTAMP"]
        vals = [status]
        for k, v in kwargs.items():
            sets.append(f"{k}=?")
            vals.append(v)
        vals.append(campaign_id)
        conn.execute(f"UPDATE campaigns SET {', '.join(sets)} WHERE id=?", vals)
        conn.commit()
        logger.info("Campaign %d status: %s", campaign_id, status)
    
    try:
        # STAGE 1: Scrape
        update_status("scraping")
        companies = scraper_manager.run_all_scrapers(campaign_id, filters)
        update_status("enriching", total_scraped=len(companies))
        
        if not companies:
            update_status("complete", error_message="No companies found matching filters")
            return
        
        # STAGE 2: Find names
        leads_created = 0
        for company in companies:
            try:
                company_row = conn.execute(
                    "SELECT * FROM companies WHERE domain=? AND campaign_id=?",
                    (company['domain'], campaign_id)
                ).fetchone()
                if not company_row:
                    continue
                
                name_result = google_name_finder.find_name(
                    company['name'], filters.get('contact_target', 'founder')
                )
                conn.execute("""
                    INSERT INTO leads (company_id, campaign_id, first_name, last_name,
                                      full_name, title, linkedin_url, status)
                    VALUES (?,?,?,?,?,?,?,'pending')
                """, (company_row['id'], campaign_id,
                      name_result['first_name'], name_result['last_name'],
                      name_result['full_name'], name_result['title'],
                      name_result['linkedin_url']))
                leads_created += 1
            except Exception as e:
                logger.error("Failed to create lead for %s: %s", company.get('name'), str(e))
                continue
        conn.commit()
        
        # STAGE 3: Verify emails
        update_status("verifying")
        leads = conn.execute(
            "SELECT l.*, c.domain, c.name as company_name, c.employee_count "
            "FROM leads l JOIN companies c ON c.id=l.company_id "
            "WHERE l.campaign_id=? AND l.status='pending'", (campaign_id,)
        ).fetchall()
        
        verified = 0
        for lead in leads:
            try:
                emails = permutator.generate(
                    lead['first_name'], lead['last_name'], lead['domain']
                )
                best_email, confidence = smtp_verifier.verify_best(emails, conn)
                
                if confidence == "invalid" or not best_email:
                    conn.execute(
                        "UPDATE leads SET status='unverifiable' WHERE id=?", (lead['id'],)
                    )
                else:
                    conn.execute(
                        "UPDATE leads SET verified_email=?, email_confidence=? WHERE id=?",
                        (best_email, confidence, lead['id'])
                    )
                    verified += 1
                conn.commit()
            except Exception as e:
                logger.error("Verification failed for lead %d: %s", lead['id'], str(e))
                continue
        
        update_status("personalizing", total_verified=verified)
        
        # STAGE 4: Personalize
        leads_to_send = conn.execute(
            "SELECT l.*, c.* FROM leads l JOIN companies c ON c.id=l.company_id "
            "WHERE l.campaign_id=? AND l.verified_email IS NOT NULL "
            "AND l.status='pending'", (campaign_id,)
        ).fetchall()
        
        for lead in leads_to_send:
            try:
                about_text = about_scraper.fetch(lead['website'])
                if about_text:
                    conn.execute(
                        "UPDATE companies SET about_us_text=? WHERE id=?",
                        (about_text, lead['id'])
                    )
                
                subject, body = ai_personalizer.generate(
                    dict(lead), dict(lead), template
                )
                conn.execute(
                    "UPDATE leads SET personalized_subject=?, personalized_body=? WHERE id=?",
                    (subject, body, lead['id'])
                )
                conn.commit()
            except Exception as e:
                logger.error("Personalization failed for lead %d: %s", lead['id'], str(e))
                continue
        
        # STAGE 5: Send in batches
        update_status("sending")
        ready_leads = conn.execute(
            "SELECT * FROM leads WHERE campaign_id=? AND status='pending' "
            "AND verified_email IS NOT NULL AND personalized_subject IS NOT NULL",
            (campaign_id,)
        ).fetchall()
        
        sent = 0
        batch_size = config.SEND_BATCH_SIZE
        for i in range(0, len(ready_leads), batch_size):
            batch = ready_leads[i:i+batch_size]
            for lead in batch:
                success = email_sender.send(dict(lead), sequence_step=0, db_conn=conn)
                if success:
                    sent += 1
                else:
                    # Check if it stopped due to daily limit
                    mailbox = mailbox_manager.get_available_mailbox(conn)
                    if mailbox is None:
                        logger.info("Daily limit reached. Stopping sends for today.")
                        update_status("paused_limit", total_sent=sent)
                        conn.close()
                        return
        
        update_status("complete", total_sent=sent)
        logger.info("Campaign %d complete. %d emails sent.", campaign_id, sent)
    
    except Exception as e:
        logger.error("Campaign %d pipeline crashed: %s", campaign_id, str(e))
        update_status("error", error_message=str(e))
    finally:
        conn.close()
```

---

## REQUIREMENTS.TXT

```
fastapi==0.110.0
uvicorn[standard]==0.27.0
playwright==1.42.0
beautifulsoup4==4.12.3
requests==2.31.0
googlesearch-python==1.2.3
gspread==6.0.2
google-auth==2.28.0
python-dotenv==1.0.1
dnspython==2.6.1
anthropic==0.21.3
python-multipart==0.0.9
websockets==12.0
aiofiles==23.2.1
```

---

## SETUP — Step by Step

```bash
# On Replit: skip steps 1-3, Replit handles the environment
# On your own machine:

# 1. Create project folder
mkdir bridigix-engine && cd bridigix-engine

# 2. Python virtual environment
python -m venv venv
source venv/bin/activate

# 3. Install
pip install -r requirements.txt
playwright install chromium

# 4. Create .env (copy .env.example, fill in Brevo credentials)

# 5. Create logs folder
mkdir logs

# 6. Init database
python database/db.py
# Should print: "Database initialised successfully."

# 7. Run server
uvicorn main:app --reload --port 8000

# 8. Open in browser: http://localhost:8000
```

---

## FINAL CLAUDE CODE / REPLIT PROMPT

```
Build me a Python FastAPI application called "Bridigix Engine".
This is a complete automated cold email outreach system for a recruitment agency.

Read this entire specification document before writing any code.
Do not begin coding until you have read all sections.

[PASTE ENTIRE SPEC DOCUMENT HERE]

Build every file in this exact order. Finish each file completely before moving on.
Do not skip, summarize, or write placeholder functions.

ORDER:
1.  logs/ directory creation in main.py startup
2.  .gitignore
3.  .env.example
4.  requirements.txt (exact versions as specified)
5.  database/db.py (all 9 tables + init_db() + __main__ runner)
6.  config.py (auto-detect mailboxes, all settings)
7.  scrapers/base_scraper.py (BaseScraper class, retry logic, user agents)
8.  scrapers/google_name_finder.py
9.  scrapers/wellfound.py
10. scrapers/hacker_news_hiring.py
11. scrapers/remote_ok.py
12. scrapers/we_work_remotely.py (requests + BeautifulSoup)
13. scrapers/yc_jobs.py (Playwright)
14. scrapers/indeed.py (Playwright + user agent rotation)
15. scrapers/glassdoor.py (Playwright)
16. scrapers/google_jobs.py (googlesearch-python)
17. scrapers/product_hunt.py (Playwright)
18. scrapers/crunchbase.py (enrichment only)
19. scrapers/career_pages.py (fallback direct scraper)
20. scrapers/scraper_manager.py (orchestrates all, deduplication, domain blocklist)
21. email_tools/permutator.py
22. email_tools/smtp_verifier.py (all 4 tiers)
23. personalization/about_scraper.py
24. personalization/ai_personalizer.py (Claude haiku, rate limited, fallback)
25. outreach/mailbox_manager.py
26. outreach/templates.py
27. outreach/email_sender.py (Brevo SMTP, pixel, contacted_log)
28. outreach/followup_scheduler.py
29. tracking/tracker.py (real GIF bytes + IMAP scanner)
30. output/csv_writer.py
31. output/sheets.py (skip gracefully if no creds)
32. frontend/index.html
33. frontend/dashboard.html (WebSocket live updates)
34. frontend/inbox.html (thread view + manual reply)
35. main.py (all endpoints + WebSocket + BackgroundTask pipeline)

HARD REQUIREMENTS:
- Use logging module in EVERY file (write to logs/bridigix.log AND terminal)
- Zero hardcoded credentials. All from .env via python-dotenv.
- Every function: try/except with logger.error. No silent failures.
- All scrapers inherit BaseScraper and use scrape_with_retry()
- Deduplication: scraped_domains + contacted_log as Python sets loaded at start
- Campaign pipeline runs as FastAPI BackgroundTask, updates status at each stage
- SMTP verifier: 4 tiers as specified. Port 25 → port 587 fallback.
- Brevo SMTP for sending. Gmail address as From. Brevo key as password.
- Tracking pixel returns exact GIF bytes specified with no-cache headers.
- Follow-up scheduler: check replied/bounced/opted_out/sequence_complete before sending.
- All follow-ups set In-Reply-To header.
- AI personalization: rate limit to 1 call per 6 seconds. Always fallback on error.
- All API responses match exact JSON schemas in the spec.
- Dashboard WebSocket pushes every 10 seconds.
- Inbox reply sends via smtplib, sets In-Reply-To.

After building everything run:
1. python database/db.py → confirm "Database initialised successfully."
2. uvicorn main:app --reload --port 8000
3. Show me the campaign form, dashboard, and inbox pages.

```

# Bridigix Engine — PRODUCTION SPEC v5 (ULTRA-WIDE)
### Author: Bridigix Founder | Access Level: Restricted

## 1. ACCESS SECURITY (Simple Gateway)
To prevent unauthorized use, the `main.py` will implement an "Access Key" barrier.
- **Access Phrase:** `iamgoingtooutreachcompanies`
- **Implementation:** A FastAPI dependency will check for this key in a cookie or header. If missing, the app redirects to a clean "Access Denied" login page.

## 2. THE "WIDE REACH" SCRAPING UPGRADES
In addition to v4 sources, these four "Master Scrapers" are added to cover all niches:

### A. The "Aggregator of Aggregators" (Google Jobs)
- **Logic:** Instead of niche-specific scrapers, this uses a Google Jobs scraper/API.
- **Impact:** Accesses listings from thousands of tiny boards (medical, construction, local) that Google already indexes.

### B. The "Direct-to-Site" Scraper
- **Footprint:** `site:*/careers "Hiring" [Niche]`
- **Logic:** Scans the open web for career pages that aren't even listed on job boards yet. This finds "hidden" leads.

### C. The "Technographic" Scraper
- **Logic:** Integrates a tool (like BuiltWith) to find companies based on tech stack.
- **Example Query:** "Companies using React + Stripe + Shopify."
- **Use Case:** Targets companies by their technology needs rather than just active job ads.

### D. Social Signal Scraping (LinkedIn Status)
- **Logic:** Scrapes Google Search for LinkedIn "Status Posts" containing hiring keywords.
- **Impact:** Captures founders who post "We are hiring" as a status update before posting a formal ad.

## 3. HUMAN-IN-THE-LOOP SAFETY GATE
To avoid the "Too Broad" trap where quality drops:
- **New Stage:** Stage 4.5 (Review Stage).
- **Function:** The engine pauses after generating personalized lines.
- **Dashboard Action:** An "Approve Leads" button appears. You can manually delete any bad leads or edit the AI line before sending.
- **Status Flow:** `pending_personalization` → `pending_review` → `approved` → `sending`.

## 4. DELIVERABILITY & WARM-UP LOGIC
Protecting your mailbox health is mandatory for high volume.
- **Warm-up Mode:** In `mailbox_manager.py`, new mailboxes start with a limit of 5 emails/day.
- **Scaling:** Every 24 hours of activity, the limit increases by 5 until it reaches the 50-email cap.
- **Domain Blocklist:** A global `blocklist.txt` file where you can add domains (e.g., your own, competitors) that the engine will *never* contact.

## 5. DYNAMIC TEMPLATE VARIABLES
The UI Template editor now supports:
- **Niche-Specific Templates:** Save different templates for "Tech," "Solar," or "Retail."
- **Variable Mapping:** `{first_name}`, `{company_name}`, `{personalized_line}`, and `{job_title}`.

## 6. EXECUTION RULES
- **Personalization:** Claude 3.5 Sonnet analyzes the "About Us" and "Job Post" to write a human opener.
- **Tone:** Human, punchy, 3rd-grade level simplicity. No "corporate speak."
- **Verification:** 4-tier SMTP check (Port 25/587) remains the mandatory gate.


