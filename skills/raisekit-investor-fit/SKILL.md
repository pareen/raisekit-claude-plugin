---
name: raisekit-investor-fit
description: Checks how well one investor or fund fits the founder's company before any outreach, using RaiseKit's directory profile and company match. Compares stage, check size, thesis and sector, geography, recent portfolio and what they pass on, then gives a plain verdict (strong, possible, weak or not a fit) with the evidence for each point and offers to add the investor to the pipeline. Use when the founder asks "is this VC a fit", "should I pitch", "does this fund invest in", "fit check on" or "is it worth reaching out to".
license: ISC
metadata:
  triggers: "is this investor a fit; should I pitch this fund; fit check; worth reaching out to"
  contract: "reads: directory profile, company.md, company match, pipeline; writes: company.md after the founder confirms it, pipeline only after a yes; sends: never"
---

# RaiseKit investor fit

One investor, one honest verdict, every point backed by something the tools returned.

## Requirements

- RaiseKit connector (https://raisekit.co/mcp). If a RaiseKit tool reports a sign-in or plan problem, call `auth_whoami` and tell the founder exactly what it says.

## Steps

1. **Find the investor.** Call `search` with the name or firm. If more than one result could be right, ask the founder to pick. Then call `fetch` with the `vc:` or `fund:` id for the full profile. For a fund, `directory_find_investors` can name the partner who covers the founder's sector.
2. **Get the company facts.** Call `company_get_profile`. If no company.md is saved, write one yourself from what you already know about the startup (this conversation, your memory, files the founder shared, their site or docs if you can read them), show it for a quick confirm, and ask only about real gaps such as round size. Save it with `company_save_profile`.
3. **Run the match.** Call `intel_match_company` (with no facts passed it uses the saved company.md). Note whether this investor appears in the matches, with its fit score and reason. If the tool says there is not enough information, ask the founder for exactly what it lists.
4. **Compare point by point.** For each of stage, check size, thesis and sector, geography, recent portfolio (overlaps or conflicts) and what they pass on, write one line with the evidence. If a profile field is empty, write "Not on file".
5. **Give the verdict.**
   - Not a fit: stage or check size is clearly outside the raise, or they pass on this sector.
   - Strong: stage, check size and thesis all line up and the match lists them.
   - Possible or weak: in between; say what would change the answer.
6. **Offer the next step.** If the investor is not in the pipeline (check `pipeline_overview`), ask "Add them to your pipeline?" and on yes call `pipeline_add_investor` with the id from step 1. If they are already in it, say so and show the stage.

## Output format

```
## Fit check: <Investor>, <Firm>
Verdict: <Strong | Possible | Weak | Not a fit>

| Point | Them | You | Fit |
|---|---|---|---|
| Stage | ... | ... | yes / no / unclear |
| Check size | ... | ... | ... |
| Thesis / sector | ... | ... | ... |
| Geography | ... | ... | ... |
| Portfolio | overlaps: ... | | conflict? |
| Passes on | ... | | ... |

Best reason to reach out: <one line>
Biggest risk: <one line>
```

## Guardrails

- Only state facts the tools returned. Never guess a check size, a thesis or a portfolio company.
- Never contact the investor or send anything. Adding to the pipeline only after the founder says yes.
- A weak or not-a-fit verdict is useful; say it plainly.
