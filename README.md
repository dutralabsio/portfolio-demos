<div align="center">

# Dutra Labs IO · Engineering Portfolio

**Interactive Product Demonstrations**

Web Development · SaaS · CRM · Software Quality · AI-Assisted Development

*Understand the problem. Build with purpose. Validate responsibly.*

**ECE+H | Responsible Engineering**

[Explore the projects](#project-showcase) · [Technical approach](#technical-approach) · [About the author](#about-the-author)

</div>

---

## About this portfolio

Technology is most meaningful when it helps people solve real problems.

This repository brings together three independent, interactive product demonstrations from **Dutra Labs IO**. It was created to give recruiters, engineering teams, and other technology professionals a practical way to explore product ideas, user interfaces, and selected application workflows directly in the browser.

Rather than presenting screenshots alone, each demonstration invites visitors to interact with a simplified experience and understand the reasoning behind the product.

The demonstrations are intentionally separate from the underlying applications. They represent selected workflows from projects in the MVP and testing phase, not complete production systems or commercial services.

This portfolio complements my professional background in IT operations, infrastructure, technical support, incident management, and software quality. It also reflects my ongoing development in web engineering, digital product design, and responsible AI-assisted development.

## Project showcase

| Project | Focus | Interactive prototype | Public deployment |
| :--- | :--- | :--- | :--- |
| Dutra Launch | Web development and responsive digital experiences | Initial version prepared | Pending |
| iVuppii | SaaS and digital storefronts for local businesses | Initial version prepared | Pending |
| Dutra CRM | Customer relationship management and commercial workflows | Initial version prepared | Pending |

> The initial HTML prototypes have been prepared. Browser validation, repository integration, asset review, and GitHub Pages publication are pending. Public links will be added when verified.

### 01 / Dutra Launch

**Web Development & Digital Experiences**

Dutra Launch explores how businesses can translate their identity, services, and goals into a clear and responsive web presence.

The demonstration introduces a lightweight website preview experience based on predefined local templates.

**Explore:**

- Business segment selection and template previews.
- Color palette customization.
- Desktop and mobile preview modes.
- A simplified journey from understanding requirements to prototyping and implementation.
- Contextual guidance through Dlinho AI.

**Engineering focus:** responsive layouts, reusable UI patterns, visual consistency, user experience, and requirements-driven design.

The preview uses predefined templates. It does not generate a production website or initiate a service request.

### 02 / iVuppii

**SaaS & Digital Commerce for Local Businesses**

The iVuppii concept focuses on making digital storefronts easier to use for small businesses. It brings products, offers, and customer-facing information together, with a purchasing journey designed around direct communication with the merchant.

**Explore:**

- Example storefronts for local retail businesses.
- Product discovery and storefront navigation.
- A simulated shopping cart and order summary.
- A simulated WhatsApp order handoff.
- An illustrative comparison of subscription plans.
- Contextual guidance through Dlinho AI.

**Engineering focus:** SaaS product thinking, customer journeys, UI state management, responsive commerce interfaces, and clear separation of product and payment responsibilities.

No WhatsApp messages are sent, subscriptions created, or payments processed by this demonstration. Illustrative prices and plan details are not binding commercial offers.

### 03 / Dutra CRM

**Customer Relationship Management & Sales Operations**

Dutra CRM explores how a business can organize commercial relationships, follow-ups, and sales opportunities within a unified workspace.

**Explore:**

- Agenda and follow-up views.
- A simplified lead pipeline.
- Simulated opportunity progression between stages.
- Proposal-related workflows.
- Demonstrative DL Copilot and Dlinho AI entry points.

**Engineering focus:** workflow design, interface state, business rules, dashboard organization, and usability in operational environments.

All CRM records are fictional. The pipeline is a conceptual simplification of the product, and changes in the demonstration do not update any production system.

## Meet Dlinho AI

**One contextual guide, three product experiences.**

Dlinho AI is a character designed to make the Dutra Labs IO ecosystem more approachable. Its purpose is to guide visitors, explain features, and help them explore unfamiliar workflows in a friendly, accessible way.

Within this portfolio, Dlinho uses predefined responses and lightweight browser interactions. The experience illustrates the intended direction of a contextual assistant without connecting to a live AI model, external knowledge base, or production support system.

The broader Dlinho AI concept is distinct from DL Copilot: Dlinho focuses on contextual orientation, while the Copilot concept supports more operational tasks. No live ticket creation, external messaging, or autonomous actions are enabled in these demos.

## Technical approach

The portfolio deliberately favors a small, transparent implementation over reproducing the complexity of the original products.

| Layer | Portfolio implementation |
| :--- | :--- |
| Structure | HTML5 |
| Presentation | CSS3, responsive layouts, product-specific visual identity |
| Interaction | Vanilla JavaScript and browser-side state |
| Content | Fictional sample records and predefined responses |
| Backend | None required |
| Authentication | Not required for demonstrations |
| AI integration | Simulated contextual guidance |
| Hosting | GitHub Pages (planned) |

The current prototypes are self-contained HTML files with embedded styles and scripts. Their interfaces are currently in Brazilian Portuguese. A bilingual portfolio entry page is planned.

### Broader product engineering context

The underlying Dutra Labs IO projects involve practical exploration of React, TypeScript, Vite, Tailwind CSS, Supabase, Git, GitHub, and Vercel, as well as REST APIs, authentication, database integration, and software testing.

Those technologies describe the broader product development context. They are **not** runtime dependencies of the static demonstrations, nor does this repository claim to reproduce their production architecture or security controls.

### Repository structure

The target GitHub Pages layout is:

```text
portfolio-demos/
├── index.html                 # Portfolio entry point
├── README.md                  # Project documentation
├── .gitignore                 # Local/private file exclusions
├── .nojekyll                  # Static publishing configuration
├── assets/                    # Reviewed public visual assets
├── dutra-launch/
│   └── index.html             # Dutra Launch demonstration
├── ivuppii/
│   └── index.html             # iVuppii demonstration
└── dutra-crm/
    └── index.html             # Dutra CRM demonstration
```

This is the planned repository structure. The initial prototypes currently exist as `dutra-launch-demo.html`, `ivuppii-demo.html`, and `dutra-crm-demo.html` and will be integrated into their respective directories.

## Running the demonstrations locally

Once the corresponding HTML files are available, open them in a modern browser. No package installation, build command, API key, database, or account registration is required for the standalone prototypes.

For the published portfolio, the intended entry point is `index.html`. The individual demonstration pages are designed to be accessible independently.

## Responsible engineering — ECE+H

Responsible engineering is the guiding principle behind this initiative. I believe technology should be useful, understandable, maintainable, and developed with consideration for the people who use it.

My approach is built around:

- Understanding the problem before selecting a technology.
- Keeping the solution proportional to the actual need.
- Making interfaces clear and accessible.
- Treating security and privacy as engineering responsibilities.
- Investigating issues using evidence and reproducible observations.
- Testing important workflows rather than relying on visual appearance alone.
- Using AI as an engineering support tool, with human review and accountability.
- Improving products incrementally and documenting important decisions.

The goal is not to demonstrate complexity for its own sake, but to communicate how technical decisions support useful product experiences.

## Security, privacy & demonstration boundaries

This repository is intended for public, educational, and professional portfolio use. Its scope is restricted to standalone demonstrations.

- No production credentials, private environment variables, API secrets, or proprietary backend code should be committed.
- No real customer records or confidential business information should be included.
- No live authentication, payment processing, subscriptions, or outbound messages are part of the demonstration scope.
- No analytics or external AI service is required for the current prototypes.
- Any visual material derived from product recordings must be reviewed for privacy and publication rights before upload.

Public repository visibility is not a substitute for a security review. The demos do not validate the security, availability, or readiness of the underlying production applications.

## Quality & publication checklist

The following checks define the intended release gate for the public portfolio. They are not a claim of completed testing.

- [ ] Integrate the three standalone prototypes into the repository.
- [ ] Create the central portfolio entry page.
- [ ] Review visual assets for privacy and publication rights.
- [ ] Verify that no secrets or real customer information are present.
- [ ] Validate navigation and core interactions in desktop browsers.
- [ ] Check responsive behavior on mobile devices.
- [ ] Review keyboard navigation, focus behavior, contrast, and reduced-motion preferences.
- [ ] Verify demonstration labels and simulated action boundaries.
- [ ] Review all external links and illustrative commercial information.
- [ ] Publish through GitHub Pages and verify every public route.
- [ ] Add the verified demonstration links to LinkedIn.

## About the author

**William Abreu — Dutra Labs IO**

My professional background brings together IT operations, technical support, infrastructure, monitoring, incident management, and software quality. Through Dutra Labs IO, an independent project developed in parallel, I continue to expand my knowledge of software architecture, digital products, and web application development.

I enjoy understanding how systems work, investigating problems, and translating technical concepts into practical experiences. This portfolio is a way to share that learning process and show how product thinking, operational experience, software quality, and AI-assisted development can complement one another.

I am open to new professional opportunities in IT Operations, NOC, Infrastructure, Technical Support, Incident Management, and Software Quality, while continuing to develop independent projects as part of my ongoing technical growth.

[GitHub · Dutra Labs IO](https://github.com/dutralabsio)

## Feedback & usage

Constructive feedback on usability, accessibility, software quality, and engineering practices is welcome.

The repository is publicly visible for professional evaluation and demonstration. No open-source license is currently granted. Public visibility does not imply unrestricted permission to reuse, redistribute, or commercially exploit the code, brand identity, or visual assets. Third-party assets remain subject to their respective rights and terms.

---

<div align="center">

**Dutra Labs IO**

*Build useful. Keep it human. Evolve continuously.*

ECE+H · Responsible Engineering

Thank you for exploring this portfolio.

</div>
