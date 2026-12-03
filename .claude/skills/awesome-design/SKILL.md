---
name: awesome-design
description: Library of 134 DESIGN.md files describing the design language of real product websites (Airbnb, Stripe, Linear, Vercel, Notion, Apple and more). Use when the user asks for a page, component or UI that looks like a named brand or site ("make it look like Stripe", "Linear-style dashboard"), wants a design reference or style to follow, or asks which design systems are available.
---

# Awesome DESIGN.md

Each folder in `design-md/<site>/` holds a `DESIGN.md`: the colors, typography, spacing,
components and tone of that site, written for an AI agent to build from.

## How to use

1. Pick the site the user named. If they named none, suggest two or three that fit the brief
   from the list below and ask, or pick the closest match and say which one you used.
2. Read `design-md/<site>/DESIGN.md` in full before writing any UI code.
3. Build with its tokens and rules: colors, type scale, spacing, radii, shadows, component
   patterns and voice. Keep to one DESIGN.md per page; do not mix two systems.
4. Use it as a style reference only. Never copy the brand's logo, name, trademarks or copy
   into the user's page, and do not present the result as the real brand's site.

To find a site by keyword, search the folder (for example `grep -ril "dashboard" design-md`).

## Available sites

1win, airbnb, airtable, algolia, aljazeera, anthropic, apple, arc, basecamp, binance, bitbucket, bmw, bmw-m, bugatti, cal, character, chase, circleci, claude, clay, clickhouse, cohere, coinbase, composio, cursor, databricks, deepseek, dell-1996, deloitte, dji, docker, dribbble, elevenlabs, expo, ferrari, figma, framer, gamma, gemini, ghost, gitbook, github, gitlab, hashicorp, hp, huggingface, ibm, intercom, jenkins, jobright, kraken, lamborghini, langchain, linear.app, loom, lovable, mastercard, mckinsey, mercury, meta, midjourney, minimax, mintlify, miro, mistral.ai, mixpanel, monday, mongodb, mydealz, nerdwallet, netlify, nike, nintendo-2001, notion, nuxt, nvidia, ollama, openai, opencode.ai, oracle, oura, palantir, paypal, perplexity, pinterest, planetscale, playstation, posthog, prisma, ramp, raycast, renault, replicate, replit, resend, retool, revolut, runwayml, sanity, sap, sentry, shopify, sketch, slack, snowflake, spacex, spotify, squareup, starbucks, storybook, stripe, suno, supabase, superhuman, svelte, tailwindcss, tesla, theverge, threads, todoist, together.ai, uber, v0, vercel, vite, vodafone, voltagent, warp, webflow, wired, wise, x.ai, ysl, zapier

Source: https://github.com/VoltAgent/awesome-design-md (commit dd50aa8, MIT license).
