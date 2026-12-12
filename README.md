# Production Delay Prevention Checklist

A responsive, dependency-free lead-magnet website for manufacturing owners and operations leaders.

## Features
- 9-point interactive production-delay self-assessment
- Live score and indicative result bands
- Practical automation opportunity mapping
- Mobile-responsive layout
- Assessment summary download

## Lead capture status
The form is intentionally in **demo mode**. It does not transmit or persist personal data; it downloads a local assessment summary. Before using this as a live lead-generation campaign, connect a consent-aware CRM/form endpoint and update the notice accordingly.

## Deployment
This repository is configured for the existing Vercel project associated with this repository (homepage URL currently set in GitHub). A push to the production branch should trigger its deployment if the Vercel integration remains connected.

The site is a static `index.html` and needs no build step.
