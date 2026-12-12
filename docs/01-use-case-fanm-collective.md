# 01 — Use case: The FANM Collective

> Status: research draft (December 2026). The product owner has not yet given a written product brief, so the use case below comes from public sources only. Every point marked **Assumption** needs the owner to confirm it before agents build on it.

## 1. What public sources say about the name

| Finding | Source | Confidence |
|---|---|---|
| A Clubhouse club called "The Fanm Collective" exists. Its listed members include profiles tied to women-founder and Black-women-investor clubs ("Women Founders Unite", "Black Women Who Invest", "Women Founders Club"). | [clubhousedb.com – member profile 1](https://clubhousedb.com/user/maggylathan), [profile 2](https://clubhousedb.com/user/ooh_lala_malika), [profile 3](https://clubhousedb.com/user/corineduv) | Low: a third-party directory of an audio-chat club, with no mission statement |
| No registered organization, website or press coverage under the exact name "FANM Collective" turned up in Miami or Florida. | Web search, December 2026 | Medium |
| "FANM" is also the acronym of an established Miami-Dade nonprofit, the **Family Action Network Movement**. A separate listing for "Haitian Women of Miami (FANM)" also exists; it was not confirmed whether the two are the same organization. Family Action Network Movement's SheThrive program is a women's-empowerment program for women in low-income Miami-Dade communities. | [Give Miami Day – FANM SheThrive](https://www.givemiamiday.org/story/SheThrive) | High that it exists. **Name-collision risk**: The FANM Collective is a different entity, and branding must not imply any link to it. |
| "Fanm" is Haitian Creole for "woman" or "women". The name points to a Haitian or Caribbean women's community. | General language knowledge (no source fetched) | High |

**What this means for the team:** "The FANM Collective" is best read as a **community of Black (and especially Haitian and Caribbean) women entrepreneurs in South Florida**. Its likely job is to connect members to funding, knowledge and each other. The app is the community's mobile home base.

## 2. The market (public data)

- **Growth:** Wells Fargo's 2026 *Impact of Women-Owned Businesses* report, as cited by theGrio, says Black women-owned employer businesses grew about 13% from 2024 to 2025, against 4.4% for women-owned businesses overall. ([theGrio](https://thegrio.com/2026/03/18/black-women-are-the-fastest-growing-demographic-of-entrepreneurs-but-whats-driving-the-trend))
- **Scale gap:** 2023 Census data cited by Brookings shows only 3.1% of Black-women-owned businesses have employees, against 8.6% of all women-owned businesses. Their average revenue is about one-sixth that of all women-owned businesses. ([Brookings – Capital, connections and contracts for Black women entrepreneurs](https://www.brookings.edu/articles/capital-connections-and-contracts-for-black-women-entrepreneurs/))
- **Capital gap:** Black-owned startups received about 0.3% of U.S. venture funding in 2025, according to a secondary source; its methodology was not published. Brookings reports fewer than 100 Black women had raised $1M+ in venture capital as of 2020. ([Essence – scaling gap](https://www.essence.com/news/money-career/black-women-entrepreneurs-scaling-gap/), [Brookings](https://www.brookings.edu/articles/capital-connections-and-contracts-for-black-women-entrepreneurs/))
- **Ownership mix:** In Census ABS data for 2022, women were the majority owners of 39% of Black-owned firms. ([Pew Research, Feb 2025](https://www.pewresearch.org/short-reads/2025/02/12/a-look-at-black-owned-businesses-in-the-us/))
- **Local base:** Miami-Dade County cites 51,285 Black-owned firms out of 468,185 firms (10.95%). The page gives no date or original source. ([Miami-Dade Economic Advocacy Trust](https://www.miamidade.gov/global/government/trusts/economicadvocacy/black-owned-business.page)) Brookings, via Yahoo News, reports that South Florida added 3,972 Black-owned businesses from 2017 to 2022, a 77% increase. ([Yahoo News](https://www.yahoo.com/news/miami-area-saw-second-highest-100000917.html))
- **Existing local support:** Babson WIN Lab Miami, the Florida Women's Business Center, FIU / Venture Miami programs and others already exist. The Collective should partner with them, not compete. ([Babson WIN Lab Miami](https://www.babson.edu/womens-leadership-institute/entrepreneurs-everywhere/win-lab/miami-win-lab/miami-entrepreneurs), [Refresh Miami – FIU-Venture Miami Demo Day](https://refreshmiami.com/fiu-venture-miami-opportunity-programs-demo-day-brings-together-female-founders-and-investors/))

Caveat: the growth and venture figures come from bank and press reports, not Census tables. Before using numbers in pitch material, pull official counts from the Census Annual Business Survey (Miami-Dade FIPS 12086).

## 3. Use case as structured fields

These fields are the hand-off format for the agent team: product, UX, content and engineering agents can each read the field they need.

| Field | Working definition (**Assumption** unless sourced) |
|---|---|
| `org_name` | The FANM Collective |
| `one_liner` | A mobile-first community app that helps Black women entrepreneurs in South Florida find funding, learn and support each other. |
| `primary_users` | Black women founders and solo business owners, many of them Haitian or Caribbean, from idea stage to early revenue (supported by §2 market data). |
| `secondary_users` | Experienced founders who mentor; community organizers and admins; sponsors and partners. |
| `core_problems` | Scattered or out-of-date funding information; little access to capital and advisors (§2 capital gap); isolation. |
| `jobs_to_be_done` | "Show me what I can apply for this week." "Help me prepare my application." "Connect me with someone who has done this." "Remind me of deadlines." |
| `candidate_features` | Funding and grant feed with deadlines; event calendar; member directory and asks; AI assistant for application drafts (server-side Claude); notifications for deadlines (web push, see doc 02); offline reading of saved resources. |
| `languages` | English first; Haitian Creole and Spanish are strong candidates for South Florida. Plan i18n from day one. |
| `devices` | Mostly phones, often mid-range Android and iPhone, sometimes on weak connections. Installable PWA, small bundle, offline-tolerant (doc 02). |
| `trust_and_safety` | Member-only spaces, moderation, no public exposure of member contact data, clear AI disclaimers on funding advice. |
| `success_metrics` | Weekly active members; applications started or submitted; deadlines met; member-reported funding won. |
| `non_goals_v1` | Payments and marketplace, native app-store builds (see doc 02 §4), complex social feed. |

## 4. Open questions for the product owner

1. Is the Collective an existing group (for example the Clubhouse community) or a new brand? Who are the admins?
2. Which counties and what geography are in scope?
3. Is membership free or paid? Does v1 need sign-in for members, or only the admin-only Agent Console gate (doc 04)?
4. Which languages are required at launch?
5. Does the Collective need to keep a clear separation from Family Action Network Movement (FANM)? We recommend it does, both legally and in branding.
