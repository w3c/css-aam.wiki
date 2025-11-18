The purpose of the CSS-AAM is to document how CSS properties map to the various Accessibility APIs. It’s been sorely needed for a long time and it feels like support has been increasing. Let’s start with gathering information and come up next steps; what do we need to do to make CSS-AAM happen?

## General information

- [PR to add CSS-AAM](https://github.com/w3c/aria/pull/2673)
- [Target repositiory](https://github.com/w3c/css-aam)
- [Exhaustive list of CSS specs](https://www.w3.org/Style/CSS/specs.en.html)
- [List of “current work” CSS specs](https://www.w3.org/Style/CSS/current-work) (includes current document state)

## CSS-AAM

- [ ] Val and Zoë to chat about the AAMs
- [x] Find any open issues related to CSS-AAM work
- [X] Email Rahim and Scott about this
- [x] Get the [minutes from yestersday discussion](https://www.w3.org/2025/11/11-aria-minutes.html#23f4)
- [ ] Fix link to commit history
- [ ] Talk about AAM tests https://github.com/web-platform-tests/wpt/pull/53733/files
- [x] Talk with Mia and Jamie
- [ ] Socialise with the CSS WG in some way
- [ ] Look at AccName?
- [x] Make new wiki page on CSS-AAM repository
- [ ] Elaborate on purpose of this document; documentation, process, central place for discussion

## Discuss with Daniel

- [x] we are going to take over the w3c/css-aam repository
    - for issue tracking
    - wiki pages etc
- [x] Do the editors draft publishing
    - [ ] wait to publish to TR until Daniel has checked with the strategy team
    - [x] base github workflow on PDF-aam
- [x] What about other w3c process things - like getting it in our charter
    - Daniel needs to discuss with strategy team, make sure were on the same page
    - Daniel thinks its already covered; he’s going to check
    - Daniel said there’s wording in the charter that covers expanding mapping

## Discuss with Mia

Jamie and Zoë chatted with [Mia](https://www.miriamsuzanne.com/) to get a better understanding of the various CSS spec levels, how to distinguish them, and if she knew any cases where CSS would impact accessibility mappings.

- [x] We looked at these specs, any thing we should be aware of in those specifically?
    - [x] Selectors Level 3, 4, & 5
        - no impact known to Mia
    - [x] Display Level 3
        - multi keyword syntax, no new values, just new syntax
        - `table` impacts mapping in Chromium, exposes layout table
        - changing `display` on a `ul` changes how it’s exposed in Safari, but not others
- [x] What’s a good way to distinguish the CSS specs/levels?
    - should be some prose at the top
    - changelof at the bottom
- [x] Is there an overview of CSS specs?
- [x] Mia will send a list
    - Sebastian Zartner works on that
    - doesnt seem to be a way to distinguish snapshots
- [x] Do you think pseudo-classes would impact accessibility? Our assumption is that it doesn’t because it’s merely a 

## Zoë’s to do
- [ ] Contact Accessibility APIs maintainers
    - [x] AX / James Craig
    - [ ] ATK / Joanie Diggs
    - [x] IA2 / Jamie Teh
    - [ ] UIA / Benjamin Beaudry
- [ ] look through core-aam
- [ ] read intro’s about APIs
- [ ] read through WPT PR
    - [ ] link?
- [x] Email Daniel & Peter about joining the editor meeting

## Ideas

- Be explicit about mappings
    - for example with selectors, be explicit that the selectors themselves don’t expose semantics, but they do select elements with those semantics
- Start with `display` or `visibility`
- Some time after that move to “CSS Custom Highlight” as a way of building concensus between browser and AT vendors
- Prose what how on like not everything in css affects the accessibility tree, but what kind of things do (maybe in the Abstract)
- No references to the previous document
- Stick with ReSpec (TPAC 2025, Friday)
- Start small but work towards comprehensive list
- Test process eg. CSS custom highlights
- Prioritise new features or potentially contentious/poorly understood features
- Integrate with WPT; it would be fantastic to add tests for the properties and mappings listed in CSS-AAM to WPT

## Contentious properties

- Should `opacity: 0` impact semantics?

## Previous work

This document was originally proposed in 2016[citation needed]. It was worked on untill about 2019, which is when it was last on the TPAC agenda; though I can’t find mention of it in the ARIA minutes for either [Monday](https://www.w3.org/2019/09/15-aria-minutes.html) or [Tuesday](https://www.w3.org/2019/09/16-aria-minutes.html) (nor the [CSS minutes](https://www.w3.org/2019/09/15-css-minutes.html) for that matter.

- [previous repo](https://github.com/w3c/css-aam)
- [open “css-aam” issues in “html-aam”](https://github.com/w3c/html-aam/issues?q=is%3Aissue%20state%3Aopen%20label%3Acss-aam)
- relevant [open issues in “css-aam”](https://github.com/w3c/css-aam/issues):
    - [guidance for `user-select`](https://github.com/w3c/css-aam/issues/7)
    - [`cursor` information](https://github.com/w3c/css-aam/issues/5)
- issues related to CSS/css-aam in “aria”:
    - [search results for “css”](https://github.com/w3c/aria/issues?q=is%3Aissue%20state%3Aopen%20CSS)
    - [Duplicates requirements of Selectors](https://github.com/w3c/aria/issues/2521)
    - [Need a process for new CSS features and accessibility mappings / review](https://github.com/w3c/aria/issues/2496)
    - [Consider providing a way for authors to customize the announcement of state](https://github.com/w3c/aria/issues/2085)
    - [fix aria-hidden text for visibility: visible;](https://github.com/w3c/aria/issues/1618)
    - [Distinguish connotative / emotion rich decorative images from "purely" decorative ones](https://github.com/w3c/aria/issues/1427)
    - [Proposal to include visible aria-hidden objects, at least in some platform trees](https://github.com/w3c/aria/issues/1185)
- issues in html-aam
    - [expose `overflow` / scrollable areas](https://github.com/w3c/html-aam/issues/358)
- CSS AAM Potential Features: [2016](https://web.archive.org/web/20170720110229/https://github.com/w3c/aria/wiki/CSS-AAM-Potential-Features) [2023](https://web.archive.org/web/20231019092408/https://github.com/w3c/aria/wiki/CSS-AAM-Potential-Features)
        - I think we should probably start from scratch, or at least look carefull at the prior work for these reviews.
- [CSS-AAM Potential Features](https://github.com/w3c/aria/blob/fe9c0d9fdda5f77449810df9535daee1fc85e647/documentation/archive/unresolved/CSS%20AAM%20Potential%20Features.md)
