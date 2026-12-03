# Internship shortlist routine (local stand-in)

_Local chat app (`chat.py`) on **qwen2.5:3b** via Ollama, 2026-12-03. A local chat app on my own Ollama model stands in for the vendor product named in the title. Every prompt, name and dataset here is mine and fictional; the vendor connectors, schedules and live web search are not reproduced, so this is a partial run._

**Saved instructions:**

```text
Career brief for Priya Natarajan (fictional): Information Systems student, graduating May 2027, wants summer 2026 data or IT internships, remote or within 30 miles of Columbus OH, paid only, no sales roles.
```


## Running the radar

**You:**

```text
Here are five made-up postings: (1) Data Intern, Northwind Freight, Columbus, paid. (2) Sales Development Intern, Brightline, remote, paid. (3) IT Support Intern, St. Brigid Hospital, Columbus, unpaid. (4) Analytics Intern, Kestrel Insurance, remote, paid. (5) Cloud Intern, Seattle only, paid. Which fit my brief and why not the others?
```

**Assistant** (30s):

Based on your brief for Priya Natarajan, a Data Systems student graduating in 2027 looking for a summer 2026 internship in the Columbus, OH area, let's evaluate the five postings:

1. **Data Intern, Northwind Freight, Columbus, paid** - This posting fits your brief. It is a paid, data-related internship within 30 miles of your desired location (Columbus, OH) and is remote or in-person, which is acceptable.

2. **Sales Development Intern, Brightline, remote, paid** - This posting does not fit your brief because it is a sales role, which is explicitly excluded.

3. **IT Support Intern, St. Brigid Hospital, Columbus, unpaid** - This posting does not fit your brief because it is unpaid, which is not acceptable.

4. **Analytics Intern, Kestrel Insurance, remote, paid** - This posting fits your brief. It is a paid, data-related internship within 30 miles of your desired location (Columbus, OH) and is remote, which is acceptable.

5. **Cloud Intern, Seattle only, paid** - This posting does not fit your brief because it is only available in Seattle, which is outside the 30-mile radius you specified.

In summary, the postings that fit your brief are:
1. Data Intern, Northwind Freight, Columbus, paid.
4. Analytics Intern, Kestrel Insurance, remote, paid.

The postings that do not fit your brief are:
2. Sales Development Intern, Brightline, remote, paid.
3. IT Support Intern, St. Brigid Hospital, Columbus, unpaid.
5. Cloud Intern, Seattle only, paid.


## Tracker

**You:**

```text
Put the fits into a tracker table: company, role, location, paid, why it fits, status (to apply), next step.
```

**Assistant** (16s):

Certainly! Here is the tracker table for the postings that fit your brief:

| Company/Company Name | Role | Location | Paid | Why It Fits | Status | Next Step |
|-----------------------|------|----------|------|-------------|--------|------------|
| Northwind Freight     | Data Intern | Columbus, OH | Paid | Fits all criteria (paid, data-related, within 30 miles of Columbus, OH, remote or in-person) | To Apply | Apply for the Data Intern position at Northwind Freight |
| Kestrel Insurance      | Analytics Intern | Columbus, OH | Paid | Fits all criteria (paid, data-related, within 30 miles of Columbus, OH, remote) | To Apply | Apply for the Analytics Intern position at Kestrel Insurance |

The next steps would be to apply for these positions. You can start by sending your resume and cover letter to the respective companies.


## Running it every morning

**You:**

```text
Write the morning prompt I'd reuse with new postings so the answer always comes back as rows for that tracker.
```

**Assistant** (43s):

Certainly! Here is a morning prompt you can reuse to generate rows for the tracker table with new postings. You can use this prompt to find and list new postings that fit your brief, and then create the corresponding rows in the tracker table.

### Morning Prompt for New Postings

**Find and list new postings that fit the following criteria:**
- **Role:** Data Intern, IT Intern, Analytics Intern, Cloud Intern, etc.
- **Location:** Within 30 miles of Columbus, OH.
- **Status:** Paid (remote or in-person).
- **Exclusions:** Sales roles, unpaid internships, and outside the 30-mile radius.

### Example Tracker Table Rows

**Northwind Freight**
- **Role:** Data Intern
- **Location:** Columbus, OH
- **Paid:** Yes
- **Why It Fits:** Fits all criteria (paid, data-related, within 30 miles of Columbus, OH, remote or in-person)
- **Status:** To Apply
- **Next Step:** Apply for the Data Intern position at Northwind Freight

**Kestrel Insurance**
- **Role:** Analytics Intern
- **Location:** Columbus, OH
- **Paid:** Yes
- **Why It Fits:** Fits all criteria (paid, data-related, within 30 miles of Columbus, OH, remote)
- **Status:** To Apply
- **Next Step:** Apply for the Analytics Intern position at Kestrel Insurance

**Example 2**
- **Company/Company Name:** TechSolutions Inc.
- **Role:** IT Support Intern
- **Location:** Columbus, OH
- **Paid:** Yes
- **Why It Fits:** Fits all criteria (paid, IT-related, within 30 miles of Columbus, OH, remote or in-person)
- **Status:** To Apply
- **Next Step:** Apply for the IT Support Intern position at TechSolutions Inc.

**Example 3**
- **Company/Company Name:** Brightline
- **Role:** Sales Development Intern
- **Location:** Remote
- **Paid:** Yes
- **Why It Fits:** Fits all criteria (paid, data-related, within 30 miles of Columbus, OH, remote)
- **Status:** Not Applicable (Sales role, not accepted)
- **Next Step:** Not applicable

You can continue to find and list new postings using this prompt, and then create the corresponding rows in your tracker table.


## Reaching out

**You:**

```text
Draft a 90-word message to a recruiter at Kestrel Insurance about the Analytics Intern role. Mark it as a draft for me to review.
```

**Assistant** (14s):

Certainly! Here is a 90-word draft message for you to review and send to the recruiter at Kestrel Insurance for the Analytics Intern role:

---

Hi [Recruiter's Name],

I am writing to express my interest in the Analytics Intern position at Kestrel Insurance. As a rising Information Systems student, I am excited about the opportunity to gain hands-on experience in data analysis and analytics. My background in statistics and programming skills make me a strong candidate for this role. I am particularly interested in how technology can drive business insights and innovation. Looking forward to the opportunity to discuss how I can contribute to Kestrel Insurance.

Thank you for considering my application.

Best regards,
Priya Natarajan

---

Feel free to review and make any adjustments before sending.
