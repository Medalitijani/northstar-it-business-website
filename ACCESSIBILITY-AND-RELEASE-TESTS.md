# Accessibility and release test plan

Northstar IT is a fictional demonstration brand. This plan is a repeatable manual test record, not a claim that every check has passed.

## Responsive layout matrix

Run each check at a narrow mobile viewport, a tablet viewport, and a desktop viewport.

- [ ] No horizontal page overflow.
- [ ] Navigation opens, closes, and remains keyboard-operable.
- [ ] Hero content and calls to action remain readable and reachable.
- [ ] Cards and grids reflow without clipping or overlap.
- [ ] Footer and contact details remain visible and usable.

## Language and direction matrix

Repeat the layout and navigation checks in French, English, and Arabic.

- [ ] Language control updates all visible interface copy.
- [ ] Arabic content uses right-to-left direction where appropriate.
- [ ] Mixed-direction email addresses, URLs, and numbers remain legible.
- [ ] No untranslated labels or broken text wrapping remain.
- [ ] Language preference behavior is consistent after reload.

## Accessibility checks

- [ ] Every interactive control can be reached and operated with a keyboard.
- [ ] Focus is visible and follows a logical order.
- [ ] Form fields have programmatic labels and useful error messages.
- [ ] Images have appropriate alternative text; decorative images are ignored by assistive technology.
- [ ] Text and control contrast are checked against WCAG contrast criteria.
- [ ] Reduced-motion preferences are respected.
- [ ] Heading levels and landmarks provide a meaningful page structure.

## Contact form regression checks

Do not change the Netlify Function or its environment-variable contract during visual work.

- [ ] Valid submission returns the expected success state.
- [ ] Required-field and malformed-input validation are handled.
- [ ] Overlong values and honeypot submissions are rejected safely.
- [ ] Disallowed origins are rejected.
- [ ] Delivery is verified in the configured destination inbox.
- [ ] Failure states do not expose API keys or internal stack traces.
- [ ] Confirm Netlify enforces the configured 5 requests per 60 seconds per client IP and domain rule; test an over-limit sequence in a preview environment and verify the expected 429 response.

## Release record

Record the date, deployed URL, commit SHA, browser/device coverage, languages tested, form test result, and unresolved defects. Mark a check complete only after observing and recording its result.
