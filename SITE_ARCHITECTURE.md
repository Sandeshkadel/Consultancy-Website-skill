# Site Architecture and Navigation

## 1. Architecture goals

The sitemap should make the business easy to understand and easy to contact. It should also allow search engines and visitors to reach meaningful information directly. Choose pages based on actual content, not an arbitrary target number.

## 2. Recommended sitemap

```text
/
├── /about
├── /services
│   ├── /services/counselling
│   ├── /services/university-shortlisting
│   ├── /services/application-support
│   ├── /services/documentation
│   ├── /services/test-preparation          (only if offered)
│   ├── /services/scholarship-guidance      (only if offered)
│   └── /services/pre-departure             (only if offered)
├── /destinations
│   ├── /destinations/australia              (example only)
│   ├── /destinations/japan                  (example only)
│   └── /destinations/[approved-country]
├── /universities
│   └── /universities/[institution-slug]
├── /process
├── /stories
│   └── /stories/[approved-story-slug]
├── /reviews
├── /team
│   └── /team/[person-slug]                  (optional)
├── /resources
│   ├── /resources/[article-slug]
│   └── /faqs
├── /contact
├── /consultation                           (or /apply)
├── /privacy-policy
└── /terms-and-conditions
```

The country names above are route examples, not assumptions about the consultancy's services. Include only approved destinations and institutions.

## 3. Navigation groups

A typical primary navigation:

- Home (logo link)
- About
- Services
- Destinations
- Universities
- Student Stories / Resources (select the one most valuable to the audience)
- Contact
- Primary CTA: Book a Consultation / Talk to an Adviser

Possible secondary links in the footer or a Resources dropdown: Team, Reviews, FAQs, News, Privacy and Terms. Do not place every route in the top-level navigation.

## 4. Route and template strategy

Prefer real, refresh-safe URLs. Each public page should return a valid page title, description, canonical URL and useful server-rendered or crawlable content. Do not depend exclusively on client-side hash navigation for a content-heavy public website unless the framework provides a reliable rendering and indexing strategy.

Use a limited number of page templates:

1. Landing page: Home.
2. Editorial page: About, Process, Contact, FAQs.
3. Listing page: Services, Destinations, Universities, Reviews, Team, Resources.
4. Detail page: Individual service, country, university, team member, story or article.
5. Conversion page: Consultation / Enquiry.
6. Legal page: Privacy and Terms.

Each template should have an agreed content schema. Reuse the template, not duplicate all the markup.

## 5. Which pages should exist?

| Page | Essential? | Create when |
|---|---|---|
| Home | Yes | Always; it is the primary overview and conversion entry point. |
| About | Usually | There is a mission, story, location, operating approach or clear reason to trust the consultancy. |
| Services | Yes | The business needs to explain what it actually provides. |
| Destinations | For study-abroad consultancies | The consultancy serves identifiable countries and can maintain accurate information. |
| Universities | Optional | There is an approved, useful institution list and a reliable way to maintain it. |
| Process | Usually | The customer journey involves multiple steps or preparation tasks. |
| Student stories | Optional, high value | Authentic case studies and written consent exist. |
| Reviews | Optional | Authentic, attributable reviews are available and may legally be republished. |
| Team | Usually | Named people and real roles improve trust and are approved for publication. |
| Resources / News | Optional | Someone owns regular updates and can verify time-sensitive claims. |
| FAQs | Usually | Repeated customer questions can be answered accurately. |
| Contact | Yes | The visitor needs a clear route to the business. |
| Consultation / Enquiry | Strongly recommended | A structured enquiry is a primary conversion goal. |
| Privacy / Terms | Required where applicable | The site collects personal data or operates in a jurisdiction requiring disclosures. Obtain suitable legal review. |

## 6. Internal linking rules

- Every page must have a route back to a relevant parent or section.
- Service pages link to a relevant process step and enquiry CTA.
- Destination pages link to approved institutions and relevant service pages.
- University detail pages link to the official institution website and a counselling enquiry; clearly distinguish official facts from consultancy commentary.
- Student stories link to the relevant service or destination only when supported.
- Resources link to their official sources and a useful next step.
- Breadcrumbs should reflect the actual route hierarchy, not merely repeat navigation labels.
- Avoid orphan pages and dead-end article pages.

## 7. URL conventions

Use short, descriptive, lowercase, hyphen-separated slugs. Keep slugs stable after launch. Use redirects when changing published URLs. Avoid query strings for canonical page identity unless the framework requires them. Do not encode names or contact data into URLs.

## 8. Content and route governance

Maintain one route registry or content manifest. For each route store: slug, page type, title, meta description, canonical path, publication state, owner, related pages and last review date. For country/university data store official source URLs and a `lastVerified` date. An outdated data record should be flagged for review, not silently presented as current.

## 9. Simpler site alternative

For a small consultancy with limited content, launch with Home, About, Services, Destinations (if relevant), Process, Team, FAQs, Contact and Privacy. Add University, Review, Resource and detail pages only when there is genuine approved material. A small complete website is better than a large site full of empty or duplicated content.
