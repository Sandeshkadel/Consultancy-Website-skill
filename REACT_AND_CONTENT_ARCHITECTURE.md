# React Components and Extracted Content Architecture

## 1. Purpose

When React is used, build the site from coherent components and keep reusable business content in typed modules, JSON or a CMS. This allows the client to update services, countries, universities, team profiles, stories/reviews, media and company documents without rewriting layout code.

Use only the current client's brief and approved assets. Do not copy content, code or media from private or unrelated repositories.

## 2. Component hierarchy

    App
      SiteLayout
        Header
        Main
          HomePage
            HeroSection
            TrustSection
            ServicesPreview
            DestinationsSection
            UniversitiesPreview
            ProcessSection
            OptionalStoriesAndReviews
            TeamPreview
            WhatsAppContactSection
        Footer

Use components for meaningful responsibilities. A page composes sections; sections compose reusable UI. Avoid one enormous component and avoid one component per paragraph when it adds no value.

## 3. Content as data

Example service shape:

    export type Service = {
      id: string;
      slug: string;
      title: string;
      summary: string;
      deliverables: string[];
      whatsappMessage: string;
      publicationState: "draft" | "published" | "archived";
    };

Example university shape:

    export type University = {
      id: string;
      slug: string;
      officialName: string;
      countrySlug: string;
      officialWebsite: string;
      officialAdmissionsUrl?: string;
      relationshipStatus: string;
      lastVerified: string;
      publicationState: "draft" | "published" | "archived";
    };

A rendered service CTA builds a WhatsApp draft naming the selected service. A university CTA names the institution and country; a separate link opens the verified official university website. Store the business WhatsApp destination in one canonical config source. Visitors must press Send manually.

Example values are illustrative only. Validate CMS/API content and URLs at the boundary. Keep contact and brand settings in one source of truth.

## 4. Example project structure

    src/
      app/
      layouts/
      pages/
        HomePage.tsx
        AboutPage.tsx
        ServicesPage.tsx
        DestinationsPage.tsx
        UniversitiesPage.tsx
        TeamPage.tsx
        CompanyDocumentsPage.tsx
        NotFoundPage.tsx
      sections/
        home/
        about/
        services/
        destinations/
        universities/
        team/
        trust/
      components/
        layout/
        navigation/
        cards/
        search/
        media/
      features/
        whatsapp/
        university-directory/
        stories-reviews/
        company-documents/
      content/
        site.ts
        services.ts
        countries.ts
        universities.ts
        team.ts
        stories.ts
        reviews.ts
        documents.ts
        faqs.ts
      lib/
        urls.ts
        validation.ts
      styles/
        tokens.css
        global.css
      assets/

Do not create empty architecture for hypothetical features. Add a ContactPage only when the user explicitly requests a dedicated Contact page. Otherwise use contextual WhatsApp sections/CTAs.

## 5. State and data handling

- Props are inputs from a parent.
- State is for values changed by user action or asynchronous results.
- Derive filtered results from canonical data and current search/filter state.
- Keep state local unless multiple components need it.
- Provide loading, error, empty and missing-record states.
- Validate external URLs and safely render rich text.
- Keep draft/private company documents and unpublished content outside public output.

## 6. Semantic JSX and accessibility

Use h1 for the page-level heading, h2 for sections, h3 for subsections, p for paragraphs, ul/ol for meaningful lists, a for navigation and external links, button for in-page actions, blockquote for attributed quotes and address for a real public office address. Maintain heading order and descriptive link text.

Use labelled search fields, keyboard-operable filters, accessible dialogs and visible focus. Video requires a poster and captions/transcript where available. Document downloads need a title and accessible text summary.

## 7. React performance and testing

Lazy-load larger routes/features when useful. Do not load video embeds/maps before needed. Use memoization only when measured. Use stable IDs for reorderable content, clean effects and avoid unnecessary state libraries.

Test URL helpers, WhatsApp draft generation, service/university data schemas, country filtering, external institution URLs, search, consented media embeds, document access, navigation, 404 and representative templates.

Official references:
https://react.dev/learn/thinking-in-react
https://react.dev/learn
