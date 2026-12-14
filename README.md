# How to Build Walmart Price Tracker With Python

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Follow this guide to learn how to track prices and availability of your desired Walmart products, and how to set up email alerts with the latest product and price change data.

See the [full blog post](https://oxylabs.io/blog/walmart-price-tracker?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877) for comprehensive explanations about each step.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877) instead.


- [What does a Walmart price tracker do?](#what-does-a-walmart-price-tracker-do)
- [1. Install libraries](#1-install-libraries)
- [2. Import libraries](#2-import-libraries)
- [3. Inspect elements to prepare XPaths](#3-inspect-elements-to-prepare-xpaths)
  * [Title](#title)
  * [Price](#price)
  * [Product link](#product-link)
- [4. Fetch Walmart category data](#4-fetch-walmart-category-data)
  * [Set API credentials](#set-api-credentials)
  * [Prepare parsing instructions](#prepare-parsing-instructions)
  * [Prepare payload](#prepare-payload)
  * [Send a POST request](#send-a-post-request)
- [5. Track Walmart price history](#5-track-walmart-price-history)
  * [Load history data](#load-history-data)
  * [Track Walmart price changes and new products](#track-walmart-price-changes-and-new-products)
  * [Save history data](#save-history-data)
- [6. Create a price alert](#6-create-a-price-alert)
  * [Configuration](#configuration)
  * [Compose email](#compose-email)
  * [Send email](#send-email)
- [7. Full source code](#7-full-source-code)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What does a Walmart price tracker do?

A price tracker watches a set of products over time rather than checking them once. Each run
collects the current title, price and link for every product in a category, compares the result
against what was stored last time, and reports what moved — including products that were not there
before.

Three pieces make that work: a reliable way to read a category page, somewhere to keep the
history, and a rule for what counts as worth telling you about. This tutorial covers all three. The
collection step uses the Walmart target with custom parsing instructions, so the response arrives
as fields rather than HTML; the history is stored between runs; and the final step sends an email
when something changes.

## 1. Install libraries
```bash
pip install requests
```
Next, you’ll have to create an Oxylabs account to get the necessary credentials for the Walmart Scraper API. Register on the [Oxylabs dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877). To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## 2. Import libraries

```python
import json
import smtplib
from email.message import EmailMessage
from pprint import pprint
import requests
```

## 3. Inspect elements to prepare XPaths

### Title

```xml
//div[@role='group']//span[@data-automation-id='product-title']
```

### Price
```xml
//div[@role='group']//div[@data-automation-id='product-price']//span[@class='w_iUH7'][1]
```

### Product link
```xml
//div[@role='group']//a/@href
```


## 4. Fetch Walmart category data
### Set API credentials
```python
username, password = "USERNAME", "PASSWORD"
```
Replace `PASSWORD` and `USERNAME` with your API credentials. 


### Prepare parsing instructions
```python
parsing_instructions = {
   "titles": {
       "_fns": [
           {
               "_fn": "xpath",
               "_args": [
                   "//div[@role='group']//span[@data-automation-id='product-title']/text()"
               ],
           }
       ]
   },
   "links": {
       "_fns": [
           {
               "_fn": "xpath",
               "_args": ["//div[@role='group']//a/@href"],
           }
       ]
   },
   "prices": {
       "_fns": [
           {
               "_fn": "xpath",
               "_args": [
                   "//div[@role='group']//div[@data-automation-id='product-price']//span[@class='w_iUH7'][1]/text()"
               ],
           },
           {"_fn": "amount_from_string"},
       ]
   },
}
```
Visit our [documentation](https://developers.oxylabs.io/products/web-scraper-api/features/custom-parser?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877) to learn more about the available functions and how to use them.

### Prepare payload
```python
url = "https://www.walmart.com/cp/electronics/3944"


payload = {
   "source": "universal",
   "url": url,
   "parse": True,
   "parsing_instructions": parsing_instructions,
}
```

### Send a POST request
```python
response = requests.post(
   "https://realtime.oxylabs.io/v1/queries", auth=(username, password), json=payload
)
print(response.status_code)
pprint(response.json())
```

## 5. Track Walmart price history
### Load history data
```python
history = {}


try:
   with open("walmart_data.json", "r") as f:
       history = json.load(f)
except Exception as _:
   pass
```

### Track Walmart price changes and new products
```python
content = response.json()["results"][0]["content"]
price_changed = []
new_products = []
for title, price, link in zip(content["titles"], content["prices"], content["links"]):
   product = {"title": title, "price": price, "link": link}
   if link not in history:
       new_products.append(product)
   elif history[link]["price"] != price:
       product["old_price"] = history[link]["price"]
       price_changed.append(product)
   history[link] = product
```

### Save history data
```python
with open("walmart_data.json", "w") as f:
   f.write(json.dumps(history))
```

## 6. Create a price alert
### Configuration
```python
# config
SMTP_SERVER, SMTP_PORT = "SERVER_ADDRESS", "SERVER_PORT"
email, email_password, destination_email = "from@email", "from_email_pass", "to@email"
```

As you can guess, you’ll have to replace these configs with appropriate data. For example, if you are using a Gmail account for sending email, you’ll have to set the `SERVER_ADDRESS` as `smtp.gmail.com` and `SERVER_PORT` must be set to `587`. `from@email` and `from_email_pass` should be set as per your sender email. Last but not least, `to@email` will be replaced with the receiver of the email notification. 

To generate an app password for Gmail, you can do the following: 

- Go to your [Google account](https://myaccount.google.com/)
- Select Security
- Select 2-Step Verification under "Signing in to Google"
- Select App passwords at the bottom of the page
- Enter a name to help you remember where you'll use the app password
- Select Generate
- Copy and save the generated password

For more details, check out [Google's support documentation](https://support.google.com/mail/answer/185833?hl=en).

### Compose email
```python
body = f"""Price Changed:
{json.dumps(price_changed, indent=2)}
New products:
{json.dumps(new_products, indent=2)}
"""
msg = EmailMessage()
msg.set_content(body)
msg["subject"] = "Walmart Price Tracking alert"
msg["to"] = destination_email
msg["from"] = email
```

### Send email
```python
server = smtplib.SMTP(SMTP_SERVER, SMTP_PORT)
server.starttls()
server.login(email, email_password)
server.send_message(msg)
server.quit()
```

## 7. Full source code
```python
import json
import smtplib
from email.message import EmailMessage
from pprint import pprint
import requests


username, password = "USERNAME", "PASSWORD"

history = {}


try:
   with open("walmart_data.json", "r") as f:
       history = json.load(f)
except Exception as _:
   pass

url = "https://www.walmart.com/cp/electronics/3944"

parsing_instructions = {
   "titles": {
       "_fns": [
           {
               "_fn": "xpath",
               "_args": [
                   "//div[@role='group']//span[@data-automation-id='product-title']/text()"
               ],
           }
       ]
   },
   "links": {
       "_fns": [
           {
               "_fn": "xpath",
               "_args": ["//div[@role='group']//a/@href"],
           }
       ]
   },
   "prices": {
       "_fns": [
           {
               "_fn": "xpath",
               "_args": [
                   "//div[@role='group']//div[@data-automation-id='product-price']//span[@class='w_iUH7'][1]/text()"
               ],
           },
           {"_fn": "amount_from_string"},
       ]
   },
}

payload = {
   "source": "universal",
   "url": url,
   "parse": True,
   "parsing_instructions": parsing_instructions,
}

response = requests.post(
   "https://realtime.oxylabs.io/v1/queries", auth=(username, password), json=payload
)

print(response.status_code)
pprint(response.json())
content = response.json()["results"][0]["content"]
price_changed = []
new_products = []
for title, price, link in zip(content["titles"], content["prices"], content["links"]):
   product = {"title": title, "price": price, "link": link}
   if link not in history:
       new_products.append(product)
   elif history[link]["price"] != price:
       product["old_price"] = history[link]["price"]
       price_changed.append(product)
   history[link] = product
   print(product)
with open("walmart_data.json", "w") as f:
   f.write(json.dumps(history))
# Send email alert
SMTP_SERVER, SMTP_PORT = "SERVER_ADDRESS", "SERVER_PORT"
email, email_password, destination_email = "from@email", "from_email_pass", "to@email"
body = f"""Price Changed:
{json.dumps(price_changed, indent=2)}
New products:
{json.dumps(new_products, indent=2)}
"""
msg = EmailMessage()
msg.set_content(body)
msg["subject"] = "Walmart Price Tracking alert"
msg["to"] = destination_email
msg["from"] = email
server = smtplib.SMTP(SMTP_SERVER, SMTP_PORT)
server.starttls()
server.login(email, email_password)
server.send_message(msg)
server.quit()
```

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Product titles | The name of every product in the tracked Walmart category |
| Prices | The price of each product at the moment of the run |
| Product links | The URL of each listing, so a result can be opened directly |
| Price history | Each run appended to a stored history file for comparison |
| Price changes | The difference against the previous run, and products newly added |
| Email alerts | A message sent when prices move, with the changed rows in it |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

## FAQ

### How often should it run?

Daily is enough for most retail price movement, and it keeps the history readable. Run it from `cron` or a scheduled task so a failed run is visible, rather than leaving a long-lived loop.

### What are parsing instructions?

A small set of XPath rules sent with the request, telling the API which parts of the page to return as named fields. The response then contains title, price and link directly — no HTML parsing on your side. See the [Custom Parser documentation](https://developers.oxylabs.io/products/web-scraper-api/features/custom-parser?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877).

### Can I track a single product instead of a category?

Yes. The category URL in the payload is the only thing that decides what is collected; point it at a product page and adjust the XPaths to match that layout.

### Why do my XPaths stop matching?

Because the markup changed, which retail sites do often. Keep the XPaths in one place — as this tutorial does — so a layout change is a small edit rather than a hunt through the code, and make the script fail loudly when a field comes back empty.

### How do the email alerts work?

The script composes a message from the changed rows and sends it over SMTP with credentials you configure. Any other channel works the same way: the alert step only needs the list of changes.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877)
- [Walmart price tracker](https://oxylabs.io/blog/walmart-price-tracker?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877) — the full write-up
- [Best Buy price tracker](https://github.com/oxylabs/best-buy-price-tracker) — the same build against another retailer
- [Web Scraper API documentation](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=walmart-price-tracker&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
