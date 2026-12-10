**[Germany Handelsregister Company Search](https://apify.com/dz_omar/germany-handelsregister-scraper?fpr=smcx63)** searches Germany's official **Handelsregister** (the common register portal of the German federal states, handelsregister.de) with its **full advanced search** and returns each company as clean, structured data. Search by **company name or keywords, register type and number, register court, federal state, legal form, location or street**, exactly as on the portal's own form, and get the **register entry, court, legal form, business address, share capital, object of the company, managing directors, board members, partners, authorised signatories (Prokura) with their signing rules, founding and articles dates and the register entries** for GmbHs, AGs, KGs, cooperatives and associations.

It is built for **KYB and compliance checks**, **B2B lead generation** (who runs a company, how much capital it has), **sales and market research** across German regions and legal forms, and **data teams** who need German register data in bulk instead of one search at a time on the portal.

## What does Germany Handelsregister Company Search do?

- 🔎 **The portal's advanced search, in bulk**: keywords with "all / at least one / exact name", similar-sounding names, federal states, register type (HRA, HRB, GnR, PR, VR, GsR), register number, all 150 register courts, 31 legal forms, location, street and country
- 👤 **Directors and signatories**: managing directors, management and supervisory board members, personally liable partners, limited partners with their liability amount, and authorised signatories (Prokura) with their signing rules
- 💶 **Company facts**: legal form, EUID, business address, share capital, object of the company, general representation rule, founding and articles dates, last register entry and the register entries themselves
- 🗂️ **Closed and deleted companies too**: tick one box to include closed register sheets and deleted branch offices, marked in every row
- 🧩 **Past the portal's 100-hit limit**: a search that reaches 100 companies is split automatically by federal state, register type, legal form and court until every company is listed
- 📄 **PDF printouts on request**: the free current, chronological and historical printouts (AD, CD, HD), saved as files and linked from each row
- ✅ **Complete rows**: every row says whether its register content was included, so nothing is silently missing

Running it on Apify also gives you **API access**, **scheduling** (re-check a watchlist of companies every week), **integrations** with Make, Zapier, n8n, Google Sheets and webhooks, and exports to **JSON, CSV and Excel**.

### What data can you extract from the German Handelsregister?

| Group | Fields |
|---|---|
| 🆔 Register entry | company name, register court, register type and number, full register entry, federal state, registered office, status (currently registered / closed), former names, EUID |
| 🏢 Company | legal name, legal form (long and short, e.g. GmbH), business address, share capital and currency, object of the company |
| 👤 People and companies in charge | managing directors, board members, partners and authorised signatories: role (in English and German), name, date of birth and town as registered, signing authority, liability amount of limited partners, register number of corporate partners |
| ✍️ Representation | the general representation rule and each person's special signing rule |
| 📅 Dates | founding date, first and current articles of association, last amendment, last register entry, number of entries |
| 📜 Register entries | every entry of the register sheet: column, position, entry number, type and text |
| 📄 Documents | the printouts the portal offers for the company, and the PDFs you asked for with their file keys |
| 🧭 Context | the search that found the company (and how a large search was narrowed), detail status, source, time of extraction |

### Why use Germany Handelsregister Company Search on Apify?

The portal shows one result list at a time, stops at 100 companies per search, and opens each company's structured content as a separate XML download. This Actor takes a whole list of names, goes past the 100-hit limit, reads the structured register content for every company and delivers everything as one dataset you can schedule, export or call over the API, with English field names and role labels. A company with its full register content costs well under one cent.

## How to search German companies in the Handelsregister

1. Click **Try** to open the Actor in Apify Console (or add it to your account).
2. Under **Company or keywords**, enter **one company name or set of keywords per line**, for example `Siemens Energy`. Choose how they are matched under **Search for records that** (contain all keywords, at least one keyword, or the exact company name) and tick **similar-sounding keywords** if you want spelling variants.
3. Narrow it down with the **register filters**: federal states, register type, register number, register court, legal form, registered office, and the **business address** (location, street, country). You can also search with filters only, for example every cooperative (`GnR`) in a location.
4. Keep **Structured register content** on (the default) for directors, capital, purpose and dates, or turn it off for the result list only. Optionally choose **PDF printouts** to save.
5. Set **Maximum companies** (start small, for example 20) and click **Start**.
6. Download the results from the **Output** tab as JSON, CSV or Excel, or fetch them over the API.

> 💡 The portal does not search with only a federal state, register type or legal form: combine them with keywords, a register number or a location. Its keyword search matches whole words (`Siemen*` is not a wildcard). The run explains any search the portal refuses in a free notice row.

> ⏱️ The register portal allows a limited number of searches and retrievals per hour from one connection, so the Actor reads the register content of each company one at a time on a few connections. Expect roughly 10 to 20 companies with full register content per minute; result lists without details are much faster.

## How much does it cost to search the Handelsregister?

This Actor uses **pay-per-event** pricing: you pay for companies delivered, not for compute time.

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Run start (per GB of memory; the default counts as one) | $0.003 | $0.0025 | $0.002 | $0.002 |
| Company found (name, register court and number, state, seat, status, former names) | $0.001 | $0.0009 | $0.0008 | $0.0007 |
| Structured register content add-on (per company read) | $0.003 | $0.0027 | $0.0024 | $0.0021 |
| PDF printout saved (per file, only when you ask for printouts) | $0.004 | $0.0035 | $0.003 | $0.0028 |

**Example costs on the FREE plan:**

- One company with its full register content: $0.003 + $0.001 + $0.003 = **$0.007**
- 100 companies with full register content: $0.003 + 100 × $0.004 = **$0.403**
- 1,000 companies with full register content: about **$4.00**
- 1,000 companies, result list only: about **$1.00**

The add-ons are charged only when the content was read or the file was saved: a company whose register content could not be read in the run is still delivered and is not charged for it. Set **Max cost per run** in the run options and the Actor stops cleanly at that budget.

## Input and output examples

### Input

```json
{
    "keywords": ["Siemens Energy"],
    "keywordMatch": "all",
    "federalStates": ["Bavaria", "Saxony"],
    "registerType": "HRB",
    "includeDeleted": false,
    "includeDetails": true,
    "documents": ["AD"],
    "maxResults": 20
}
```

| Input | What it does |
|---|---|
| `"registerCourt": "F1103"`, `"registerNumber": "215511"` | The company with this number at the Berlin (Charlottenburg) court |
| `"keywords": ["Bäckerei"]`, `"location": "Potsdam"` | Every company with "Bäckerei" in its name and a business address in Potsdam |
| `"keywordMatch": "exact"`, `"keywords": ["Siemens Energy AG"]` | Only the company with exactly this name |
| `"registerType": "GnR"`, `"location": "Leipzig"` | Cooperatives with a business address in Leipzig |
| `"includeDeleted": true` | Also closed register sheets and deleted branch offices (`"deleted": true`) |

### Output

One record per company (real output, shortened: one officer and one register entry shown; people's names and birth dates replaced):

```json
{
    "type": "company",
    "companyName": "Omterra Compressors GmbH",
    "registerEntry": "District court Leipzig HRB 33118",
    "registerCourt": "Leipzig",
    "registerType": "HRB",
    "registerNumber": "33118",
    "federalState": "Saxony",
    "registeredOffice": "Leipzig",
    "status": "currently registered",
    "deleted": false,
    "nameHistory": [
        { "position": 1, "name": "Siemens Compressor Systems GmbH", "registeredOffice": "Leipzig" },
        { "position": 2, "name": "Siemens Energy Compressors GmbH", "registeredOffice": "Leipzig" }
    ],
    "documentsOffered": ["AD", "CD", "DK", "UT", "VÖ", "SI"],
    "legalName": "Omterra Compressors GmbH",
    "legalForm": "Gesellschaft mit beschränkter Haftung",
    "legalFormShort": "GmbH",
    "businessAddress": { "street": "Klingenstraße", "houseNumber": "15", "postalCode": "04229", "city": "Leipzig", "country": null, "countryCode": null },
    "shareCapital": { "amount": 25000, "currency": "EUR" },
    "objectOfCompany": "Die Entwicklung, der Verkauf, die Konstruktion, die Fertigung, der Zusammenbau, die Inbetriebnahme sowie das Testen und Erproben von individuellen Prozessturbomaschinen ...",
    "representationRule": "Ist nur ein Geschäftsführer bestellt, so vertritt er die Gesellschaft allein. Sind mehrere Geschäftsführer bestellt, so wird die Gesellschaft durch zwei Geschäftsführer oder durch einen Geschäftsführer gemeinsam mit einem Prokuristen vertreten.",
    "managingDirectors": [{ "name": "Erika Musterfrau", "role": "Managing director" }],
    "authorisedSignatories": [{ "name": "Max Mustermann", "role": "Authorised signatory (Prokura)" }],
    "officers": [
        {
            "role": "Authorised signatory (Prokura)", "kind": "person", "roleGerman": "Prokurist(in)", "roleCode": "285",
            "name": "Max Mustermann", "firstName": "Max", "lastName": "Mustermann", "birthDate": "1980-01-01", "city": "Leipzig",
            "signingAuthority": "Gesamtprokura gemeinsam mit einem Geschäftsführer oder einem anderen Prokuristen",
            "liabilityAmount": null, "liabilityCurrency": null
        }
    ],
    "articlesFirstDate": "2016-11-03",
    "lastAmendmentDate": "2026-11-09",
    "lastEntryDate": "2026-11-30",
    "entryCount": 12,
    "registerEntries": [
        { "column": 6, "position": 1, "entryNumber": 2, "type": "Satzung", "typeCode": "009", "text": "Gesellschaftsvertrag vom 03.11.2016." }
    ],
    "documents": [
        { "type": "AD", "label": "Current hard copy printout (AD)", "fileName": "SN-Leipzig_HRB_33118+AD-20261210190526.pdf", "key": "document-U1308-HRB-33118-AD", "bytes": 35651, "url": "https://api.apify.com/v2/key-value-stores/<store>/records/document-U1308-HRB-33118-AD" }
    ],
    "_meta": {
        "detailStatus": "ok",
        "search": { "keywords": "Siemens Energy", "keywordMatch": "contain all keywords" },
        "legalFormCode": "221110",
        "registerCourtCode": "U1308",
        "registerRetrievedAt": "2026-12-10T19:05:20",
        "sourceUrl": "https://www.handelsregister.de/rp_web/erweitertesuche/welcome.xhtml",
        "scrapedAt": "2026-12-10T18:05:12.443Z"
    }
}
```

Every row carries every field (null or empty when not read), so CSV and Excel columns line up; the **Companies** and **Directors, signatories and purpose** tabs of the Output show the flat columns most people need. Texts such as the object of the company and the register entries are in German, as the register holds them; role names come in English with the German original next to them. `_meta.detailStatus` is `ok` (the register content is included), `not_requested` (you turned it off), `not_offered` (the portal offers no structured content for this company, which happens for some older entries), `unavailable` (it could not be read in this run; the company is still delivered and the add-on is not charged) or `not_charged` (your budget ran out before the add-on).

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[California Business & UCC Lien Search](https://apify.com/dz_omar/california-bizfile-scraper?fpr=smcx63)** | California business entities & UCC liens: status, registered agent and filings |
| **[realestate.com.au Agents Scraper](https://apify.com/dz_omar/realestate-com-au-agents-scraper?fpr=smcx63)** | Agents & agencies by suburb or postcode: emails, phones, listing counts & median sold price |
| **[AI Scraper](https://apify.com/dz_omar/ai-lead-extractor?fpr=smcx63)** | Emails, phones, job titles & social links from any website, plus custom AI data fields |
| **[LinkedIn Jobs Scraper](https://apify.com/dz_omar/linkedin-jobs-scraper?fpr=smcx63)** | LinkedIn job postings with salary ranges, applicant counts & the recruiter who posted |
| **[Product Hunt Scraper](https://apify.com/dz_omar/product-hunt-pro?fpr=smcx63)** | Product Hunt leaderboards, makers, reviews & comments by keyword, topic or URL |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape the German Handelsregister?

The Actor reads information that any visitor can see on the register portal without logging in, and only the free documents. The register contains personal data of directors and partners: you are responsible for how you use it, including the GDPR and marketing rules, and the portal's terms of use apply to the data (they do not allow using it to build a separate copy of the register). This is not legal advice.

### Do I need a handelsregister.de account or a login?

No. You only need your Apify account. There are no cookies, API keys or accounts to set up, and no paid documents are fetched.

### Which companies are in the Handelsregister?

Companies in the commercial register (HRA: sole traders and partnerships such as OHG and KG; HRB: corporations such as GmbH, UG and AG), plus the cooperative register (GnR), the partnership register for professionals (PR), the register of associations (VR) and the new register of civil-law partnerships (GsR).

### How does it handle searches with more than 100 results?

The portal stops every search at 100 companies. When a search reaches that limit, the Actor repeats it per federal state, then per register type, legal form and register court, until every company is listed. If a search is still over 100 with nothing left to split by, the run adds a free notice row saying so, and you can narrow it with more keywords or a location.

### Why is the register content empty for some companies?

Some older register sheets and some register types are not offered as structured content on the portal. Those companies are still delivered with everything the result list shows, their `_meta.detailStatus` says `not_offered`, and the add-on is not charged. You can save their PDF printout instead.

### Why does a search with a postal code fail?

When this Actor was built, the portal answered its own error page for every search with a postal code, also in a normal browser. The Actor tries it, and if the portal still fails, it says so in a free notice row: use **Location** instead.

### How fresh is the data?

Every search and every company's register content is read live from the register portal at run time; the `registerRetrievedAt` field shows when the register produced it.

### Can I use it through the API or on a schedule?

Yes. Start runs from the Apify API, any Apify client, Make, Zapier or n8n, or schedule them in Apify Console, for example a weekly check of your supplier list.

### What happens if a run stops part-way?

Every company is saved as soon as it is read and the run status message says what happened. Companies already delivered are not delivered or charged again.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only**: data visible to any visitor, no login, no cookies, free documents only.
- **Rate limiting**: the portal's hourly allowance is respected per connection, with back-off.
- **Data protection**: no storage of personal information or unauthorized data collection.
- **Commercial use**: suitable for business intelligence and research.
- No affiliation with or endorsement by the German federal states, the register courts or the operators of handelsregister.de is implied.

---

*Germany Handelsregister Company Search by FlowExtract API. Turn any website into structured data.*
