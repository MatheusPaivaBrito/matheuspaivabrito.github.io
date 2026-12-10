# SIB — International Branding Summit

## Overview

SIB is an international event on branding, positioning, business, behavior, and professional connections. The project rebuilt the official website as a responsive application for attendees, speakers, organizers, and visitors exploring upcoming editions.

## Objective

Present each edition clearly, including its location, dates, participants, and ticket options, while improving maintainability, discoverability, accessibility, and page performance.

## Solution

The **Angular** application organizes content by event edition. The Japan and São Paulo editions each have their own speakers, organizers, ticket options, sponsors, and editorial content. The site includes the event’s history, a public program, testimonials, a gallery, an FAQ, and information about charitable initiatives. It supports Portuguese, English, French, Spanish, and Japanese.

## Search and rendering

Prerendering produces complete HTML for public routes. Each page can carry its own title, description, canonical URL, and social preview. The site includes a sitemap, robots directives, and structured data for events, participants, and offers. The migration also addressed legacy URLs and HTTP status handling.

## Performance

Responsive WebP image variants and explicit dimensions help control transferred image size and layout shifts. The lead image is prioritized, while offscreen images and carousels load on demand. Versioned assets are cached independently of HTML documents, and dependencies can be loaded as needed.

During delivery, a mobile PageSpeed Insights check recorded the following results. Scores can vary with the network, device, content, and test conditions.

| Category | Observed score |
| --- | ---: |
| Performance | 98 |
| Accessibility | 96 |
| Best Practices | 100 |
| SEO | 100 |

## Analytics and privacy

Google Analytics 4 loads subject to prior consent. The implementation remembers the visitor’s choice, tracks page navigation when consent is granted, and was checked using the analytics test mode. The work included review of the Content Security Policy and page performance.

## Infrastructure and publishing

Docker supports reproducible builds. Nginx serves prerendered routes, canonical redirects, a dedicated not-found page, and HTTPS certificates managed through Certbot. HTML and versioned assets have separate cache policies.

## Technical stack

Angular, TypeScript, Angular SSR and prerendering, responsive HTML and CSS, ngx-translate, Swiper, Vitest, ESLint, Docker Compose, Nginx, Certbot, Google Analytics 4, and Google Search Console.

## Engineering challenges

- **Migration.** Preserve the official address and manage legacy URLs while search engines discover replacement content.
- **Search visibility.** Produce route-specific content and metadata in HTML.
- **Editorial images.** Offer responsive variants and defer media outside the viewport.
- **International editions.** Keep venue, language, currency, and participant information tied to the correct edition.
- **Consent.** Coordinate analytics loading with visitor choice and browser policy.

## Skills demonstrated

Angular and TypeScript development, static rendering and technical SEO, image optimization, accessible and responsive HTML, localization, consent-based analytics, and containerized delivery over HTTPS.

## Planned development

Edition data is kept separate from UI components. A future API and administrative interface could support edition creation, speaker and ticket updates, media management, archives, and SEO metadata.

## Result

The rebuilt site supports international editions with a public experience designed for discoverability, editorial content, and future updates.

## Project link

[Visit the official SIB website](https://siboficial.com/sao_paulo/)
