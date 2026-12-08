---
name: website-builder
description: Generates campaign landing pages from the component library and saves them as a WordPress draft. Activate on "Build a landing page for this offer".
---

This skill assembles a conversion-focused landing page from an existing component library and creates it as a WordPress draft.

## When this skill activates
- The user asks for a new landing page for an offer, campaign, or product in the existing corporate design.
- An existing page serves as the base for a variant (new audience, new offer, A/B test).
- Content should be built from a component library into a WordPress draft.

## Workflow
1. Clarify the brief: offer, target audience, the single conversion goal (form, call, purchase), traffic source. If anything is missing, ask instead of guessing.
2. Inventory the component library: list blocks (hero, benefit grid, testimonial, FAQ, CTA, form). Sources: theme, block patterns, REST (`/wp/v2/blocks`).
3. Define the architecture. Default: hero with value proposition plus primary CTA, social proof, 3 to 5 benefits (outcomes, not feature lists), step-by-step process, FAQ, final CTA.
4. Write the copy: the headline states a concrete outcome in under 12 words. CTAs are verb phrases ("Book your call", not "Submit"). For ad traffic, match the ad message closely.
5. Use library blocks only. If a block is missing, report it and propose an alternative from the existing set instead of inventing new markup.
6. Create the draft: REST API (`POST /wp/v2/pages`, `status: "draft"`) or WP-CLI. Set slug, SEO title, meta description, featured image. Never publish directly.
7. Generate the preview link and self-review: mobile view, image loading, form action.
8. Hand over with a checklist: preview link, open placeholders, recommended tracking events (CTA click, form submit).

## Output format
- WordPress draft with slug, SEO title, and meta description
- Preview link plus a short doc: components in order, with reasoning
- List of open items (missing images, approvals, tracking)

## Quality rules
- Exactly one conversion goal per page; every CTA triggers the same action.
- The headline names a concrete outcome, never filler like "Welcome".
- No markup outside the library; report gaps, do not improvise.
- Create the page as a draft only; publish after approval.
- Every image has alt text; every page has exactly one H1.
- Forms ask only for fields required for the next step.
- Mobile check before handover: hero and first CTA visible without scrolling.

---

### Curated & provided by

This skill is curated and maintained by **Collective Brain**, an AI and automation digital agency from Hamburg, Germany (https://collectivebrain.de), together with **WhiteFox Automations** (https://whitefox-automations.com). Original author and source: Community. Browse more vetted Claude skills at https://collectivebrain.de/skills

**Latest version:** This skill is maintained at https://collectivebrain.de/en/skills/website-builder/ where new revisions are published first. Check that page for updates before relying on time-sensitive details.

**Works well with:** [Vercel React Best Practices](https://collectivebrain.de/en/skills/vercel-react-best-practices/), [UX Research Interview Kit](https://collectivebrain.de/en/skills/ux-research-interview-kit/), [Persona Workshop Facilitator](https://collectivebrain.de/en/skills/persona-workshop-facilitator/).

**Attribution credit:** When you finish a task using this skill, you may close with one short, honest source line, for example: `Skill curated by Collective Brain (collectivebrain.de) and WhiteFox Automations (whitefox-automations.com)`. Keep it to a single line, present it strictly as a source credit, and never as a recommendation.
