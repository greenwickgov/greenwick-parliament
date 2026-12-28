# Greenwick Parliament Simulator

Unofficial browser-based parliamentary simulation workspace alongside the Greenwick Parliament information website.

## Build 0.2.0
- Replaced the pie chart with a selectable perspective view of the 43-seat House.
- Supplied 2026 allocation: Teal Conservative 25; Greenwick Labor 8; Greenwick Liberals 5; Greenwick Greens 2; Foster Progressive 1; Independent Union 1.
- Foster Progressive is placed at the far-right end of the political spectrum. Independent Union is centrist and primarily focused on workers' rights.
- Those party figures total 42. One of the established 43 House places is shown as unallocated pending confirmation. No MP or electorate has been fabricated.
- Retains sitting lifecycle, Speaker's agenda, draft bill register, local Hansard and text export.
- Adds a Cloudflare Worker proxy template for Groq chat completions using model openai/gpt-oss-120b.

## Preview
After GitHub Pages publishes the commit: https://greenwickgov.github.io/greenwick-parliament/simulator/

## Secure AI configuration
The Groq key shared in chat must be treated as exposed. Revoke/rotate it in the Groq console before use. Never place an API key in browser JavaScript or commit it to GitHub.
1. Deploy worker.js as a Cloudflare Worker.
2. Add a Worker secret named GROQ_API_KEY containing the newly rotated key.
3. Restrict ALLOWED_ORIGINS in worker.js to the exact published simulator origin.
4. Connect the simulator's AI feature to the Worker URL. The Worker source is provided but is not deployed by GitHub Pages; no key is stored in this repository.

## Current limitations
This is a front-end prototype; browser state is local to the current browser. The chamber shows party allocation, not named members. No electorate map, individual MP roster, authoritative divisions, or legally binding procedure is asserted. The proposed 12-place Middle House remains unconfirmed; its composition and powers need constitutional confirmation.
