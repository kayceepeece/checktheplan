# CheckThePlan: User Journey Spec

Date: Dec 10, 2026. Source: The Obi-Kwankwaso Plan for Government, 2027-2031 (80 pages, published Dec 8, 2026).
This spec is the build checklist and the test checklist. Every journey below must work on the live site.

## Product in one line
80 pages. 12 pillars. What actually changes in your house?
Three taps, under 30 seconds, no typing, no personal data. The visitor gets the exact
baseline-to-target numbers in the plan that hit their household, plus an explicit flag
where the plan gives no number, and a shareable image card.

Not a calculator. The manifesto rarely states naira price targets, so the site never
invents a naira saving. Neutral civic framing, not campaign material.

## Inputs (the only three questions)
1. Who are you? (7 personas)
   - trader: Market Trader / Shop Owner
   - farmer: Farmer / Agro-Processor
   - salary: Salary Earner
   - student: Student / NYSC / Job Seeker
   - artisan: Artisan / Driver / Rider
   - healthteacher: Health Worker / Teacher
   - parent: Parent / Homemaker / Retiree
2. Your number one monthly pressure (6)
   - food: Food and Groceries
   - fuel: Fuel, Transport and Generator
   - school: School Fees and Exam Costs
   - hospital: Hospital Bills and Drugs
   - business: Business Levies, Loans and Stock
   - data: Internet Data and Phone Bills
   No rent option: Pillar 7 housing has no rent cap, rate, or unit target, so rent
   would be a dead-end card. Rent appears in the fine print instead.
3. Household context (4)
   - kids: Kids in public school
   - elderly: Elderly or pregnant family member
   - solo: Just myself
   - employer: Employer of 1 to 5 people

Never asked: name, email, phone, state, LGA, income, spend. Zero personal data.

## Result structure (every result, no exceptions)
- Header: persona + top pressure + household context + source line naming the document.
- Section A, Your number one bill: 3 cards matched to the pressure point.
- Section B, Your livelihood: up to 3 cards matched to the persona, never repeating Section A.
- Section C, The wider shield: 2 fixed cards for everyone (inflation and debt interest,
  security and local government funds).
- Section D, The fine print: what the plan did not quantify for this profile.
  At least 2 flags on every result. This section is never empty and never hidden.
- Context bonus: 1 card matched to household context, shown inside Section A or B flow
  as "For your household", never repeating an earlier card.
- Sticky share bar: Share card, Download card, Start again.
- Footer: independent civic summary, not affiliated with NDC; zero-data notice;
  methodology link; spot-an-error link; builder credit.

Each commitment card has exactly 4 lines:
1. Pillar tag (for example, Pillar 2: Food and the cost of living)
2. Promise in plain English
3. Their numbers: 2026 baseline to 2031 target, or "Directional, no figure stated in the plan"
4. How they pay or how you verify, one line

## Journey 1: Every persona x pressure x context path (168 paths)
Entry: landing screen. Steps: tap persona, tap pressure, tap context. Outcome: result
screen matching the structure above, in under 30 seconds, no typing.
Rules that must hold for all 168 combinations:
- Section A always has exactly 3 cards, all tagged to the chosen pressure.
- Section B always has at least 2 cards, all tagged to the chosen persona.
- No card appears twice in one result.
- Section C is the same 2 cards for everyone.
- Section D always has at least 2 fine-print flags, including the pressure-specific gap.
- The context bonus card matches the chosen context or is omitted only if it would repeat.
- Every figure on every card matches manifesto.txt verbatim.
- Back buttons on steps 2 and 3 return to the previous step with the earlier choice kept.
- Changing an earlier answer re-runs the whole result from the new combination.
Failure modes to test: empty section, duplicate card, wrong pressure cards, stale result
after changing answers, result reachable with a missing answer (must not happen).

Persona expectations (Section B must feel personal):
- trader: single simplified return, MSME finance, industrial park holiday, tax floor.
- farmer: irrigation, tractor units in 774 LGAs, storage hubs, Bank of Agriculture, certified seed.
- salary: tax-free floor, minimum-wage review, pension and salary protection, metering.
- student: free WAEC/NECO/JAMB, student loans on time, digital skills jobs, data basket.
- artisan: certification for hundreds of thousands, CNG conversion, MSME finance, metering.
- healthteacher: health pay review within 12 months, health budget, education budget, teacher housing allowance.
- parent: school meals, free antenatal and delivery, pensions on time, food basket price.

Pressure expectations (Section A):
- food: food inflation, acute food insecurity, food basket price, storage and irrigation.
- fuel: grid power, metering, domestic refining, pump-price levies, CNG, energy coupons.
- school: out-of-school children, school meals, free exams, student loans, education budget.
- hospital: out-of-pocket share, insurance coverage, free antenatal and delivery, free trauma care, health budget.
- business: MSME finance, single return, tax floor, industrial parks, iDICE and Startup Act seed.
- data: no new taxes on calls and data, data basket at 5% of income, internet users, online services.

Context expectations (bonus card):
- kids: school meal or free exams card.
- elderly: free antenatal and delivery, insurance, or pension card.
- solo: data basket, metering, or tax floor card.
- employer: MSME finance or industrial park card.

## Journey 2: First visit from X
Entry: link in a post or reply, in-app browser, often slow. Steps: landing loads with
hook and one clear button, no login wall, no popups. Outcome: first tap within 5 seconds
of load. Failure modes: blank screen while scripts load, layout shift pushing the button,
in-app browser blocking share (download fallback must still work).

## Journey 3: First visit from WhatsApp
Entry: shared link or shared card image with link in caption. Steps: same as X, plus the
page title and description must read well when WhatsApp previews the link. Outcome:
visitor understands in one glance that this is about their household, not a campaign page.
Failure modes: missing or campaign-sounding preview text, heavy page timing out on 3G.

## Journey 4: First visit from Facebook
Entry: link in post or first comment, Facebook in-app browser. Steps: same landing.
Outcome: full flow works inside the in-app browser. Failure modes: Web Share unavailable
(download fallback), canvas blocked (show a clear message and keep the result readable).

## Journey 5: Share journey
Entry: result screen, sticky share bar. Steps: tap Share card. The site generates a
1080x1350 PNG client-side with persona badge, top pressure, 3 hero stat rows, 1 amber
"Not specified in plan" box, domain, date, and "Independent civic summary, not affiliated
with NDC" baked into the image. Web Share API opens the phone share sheet with the image
and a short caption with the link. If Web Share with files is unavailable, the image
downloads instead and the caption text is offered for copying. Outcome: card lands in
WhatsApp, X, or Facebook legible at phone size. Failure modes: text overflow on long
persona names, card generation failing silently, share sheet opening with no image,
caption containing party slogans or vote language (never allowed).

## Journey 6: Spot an error
Entry: footer or result link "Spot an error? Report it with the page number".
Steps: opens a prefilled email or form link asking for the card title and manifesto page.
Outcome: a report can be sent in under a minute with no account. Failure modes: dead link,
link that asks for personal data beyond a reply address the sender controls.

## Journey 7: Methodology and sources
Entry: "How this works" link on landing and footer. Steps: drawer or section opens
without losing the current answers. Content: source document and date, how cards were
picked, baseline and target rule, directional rule, fine-print rule, zero-data rule,
independence statement. Outcome: a skeptic can verify the method in under 2 minutes.
Failure modes: drawer trapping the user, answers lost on close, method text claiming
figures the cards do not show.

## Journey 8: Repeat visit and changing answers
Entry: returning visitor, or result screen "Start again" / "Change answers".
Steps: start again returns to step 1; changing one answer keeps the other two where
possible and rebuilds the result. Outcome: no stale cards from the previous combination.
Failure modes: old share card generated from previous answers, back button leaving the site
mid-flow (browser back should step back inside the flow where practical).

## Journey 9: Slow network and cheap Android
Entry: 3G or congested 4G, low-end Android, small screen (360px wide).
Rules: total page payload lean (target under 150KB before the share image, which is
generated on device), no web fonts, no framework, system fonts only, tap targets at
least 48px, text readable without zoom, result usable before any non-essential asset.
Failure modes: horizontal scroll, tiny tap targets, white screen on slow script load,
share generation freezing the page.

## Journey 10: No JavaScript or failed load
Entry: JavaScript disabled or script fails. Outcome: a plain fallback message explains
the tool needs JavaScript, names the source document, and still shows the independence
and zero-data notices. The page must never be a blank screen. Failure mode: empty body.

## Journey 11: Accessibility basics
Rules: semantic headings in order, buttons are real buttons, focus visible, colour
contrast at least 4.5 to 1 for body text, result sections labelled, share and download
actions reachable by keyboard, no information carried by colour alone (fine-print flags
also carry a text label), reduced-motion respected. Failure modes: div-only tap targets,
focus lost when screens change, amber box text unreadable.

## Accuracy rules (non-negotiable)
- Every figure verified against manifesto.txt before shipping. No invented numbers.
- Directional promises labelled "Directional, no figure stated in the plan".
- Known gaps always flagged: no petrol pump-price target, no electricity tariff bands,
  no naira exchange-rate target, no minimum-wage figure, no MSME loan rate,
  no aggregate jobs target, no rent cap.
- Debt interest uses below 35% of revenue (Pillar 3 and scorecard). The below 30%
  placeholder in the fiscal rules is noted in methodology as an internal inconsistency.
- Cut scope before cutting accuracy: fewer cards is fine, wrong numbers are not.

## Out of scope for tonight
Accounts, comments, polls, chatbot, naira savings sliders, ads, paywall, party money,
domain purchase (Vercel subdomain tonight, domain is Kaycee's decision), comparator
with other tickets, promise-tracker mode.
