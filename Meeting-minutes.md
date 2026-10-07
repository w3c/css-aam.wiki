Meeting minutes and notes from our meetings.

## 2026-10-06

- TPAC
	- We should try and get an agenda slot to discuss CSS-AAM [\[TPAC\] CSS-AAM session](https://github.com/w3c/css-aam/issues/31)
	- Any people we want to meet with?
		- Keith Cirkel? He has offered to work on this. But we should give him something to do.
		- Val for WPT tests?
		- Alan?
			- I think he was going to send us some stuff (after Hackfest), we could ask for that.
- CSS overflow, line-clamp, etc
	- [\[css-overflow\] Line-clamp and screen readers](https://github.com/w3c/csswg-drafts/issues/12859)
	- [overflow:clip and line-clamp CSS properties](https://github.com/w3c/css-aam/issues/29)
	- [\[CSS\] explicit text truncation](https://github.com/w3c/css-aam/issues/22)
	- ”What should happen to content clamped by line-clamp in the accessibility tree?”
		- Jamie: it shouldn't impact the accessibility tree
		- We want to be explicit about that
		- We need to know the intent behind these properties.
	- How does overflow: ellipsis work?
		- Doesn't change accessibility tree
	- Good argument for not messing with the accessibility tree: magnifier users

## 2026-08-11

- Move failing WPT tests to tentative
- Move WPT generation script elsewhere (repo)
- Remove WPT autogen comment from tests
- Add more elements to the WPT tests
- Await Peter’s comments on [PR #2818](https://github.com/w3c/aria/pull/2818)

## 2026-06-30

- Reviewed [PR #2818](https://github.com/w3c/aria/pull/2818)
- There should be a definition for “Included” in ARIA
- ReSpec
	- How to reference ARIA attributes?
	- How to link to specs?
		- `[[[spec-name]]]`
	- How to xref CSS?
- Should we link to the CSS spec in the abstract?
- RESOLUTION: set maximum table of contents level to three.
- RESOLUTION: each property will have a generic “top” level (`<h4>`) with the various values nested inside (`<h5>`).

## 2026-06-16 (Hackfest)

This meeting was minuted: [2026-06-16 meeting minutes (Hackfest)](https://www.w3.org/2026/06/16-aria-editors-minutes.html).