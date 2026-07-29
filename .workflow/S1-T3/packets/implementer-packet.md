# Implementer Packet — S1-T3

## Goal
Add ST with plaza|nmap|burp|threat|closing, ORDER, number keys 1-6, Esc, H help panel (ACME-updated).

## Acceptance
Keys 2-6 relocate player/camera to section starts; H toggles help; Esc closes card/help.

## Scope
S1-T3 only. Keep S1-T2 movement. Do not build gem/card collect yet (S1-T4) beyond what's needed for Esc to close card if card shell exists. Fix #help.on CSS if missing (noted in S1-T2 review). Optionally guard G until started.

## Spec ST
```js
const ST = {
  plaza:   { pos, key: 2, label: 'ACME briefing' },
  nmap:    { pos, key: 3, label: 'the NMAP sweep' },
  burp:    { pos, key: 4, label: 'the Burp proxy' },
  threat:  { pos, key: 5, label: 'the trust map' },
  closing: { pos, key: 6, label: 'the debrief' },
};
const ORDER = ['plaza', 'nmap', 'burp', 'threat', 'closing'];
```
Key 1 = title/press-start or hub.

## files_allowed
index.html

## Deliverable
`.workflow/S1-T3/results/implementer-result.md`
Do not mark queue done. Do not commit.
