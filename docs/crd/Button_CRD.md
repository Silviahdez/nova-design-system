---
id: button
name: Button
version: 0.1.0
format: 2
lifecycle: backlog
tier: core
composition: basic
category: actions
status:
  requirements: in_progress
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma:
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-15
---

# CRD: Button

---

# 1 · Requirements

## Purpose

Button lets people make something happen: save, send, delete. It shows how important each action is, and whether the action is available or already running.

## Scope

**In scope:**

* Actions on web, iOS and Android
* Buttons with a label, with a label and an icon, and with an icon only

**Out of scope:**

* Anything that takes people to another page or place: use Link (not yet in the system)

## Anatomy

* **Container**: the pressable area that holds everything else
* **Label**: the text that names the action. Absent when the Button is icon-only
* **Icon** (optional): sits before or after the label, or stands alone when the Button is icon-only
* **Spinner**: shown only while loading

## Functional requirements

* F1: Button has four variants: primary, secondary, tertiary and danger.
* F2: Danger has one look, with a filled container.
* F3: Button has three sizes: small, medium and large.
* F4: A Button with a label has an icon before the label OR after it, never both.
* F5: An icon-only Button has exactly one icon and no label.
* F6: Icon-only is available in every variant and size.
* F7: An icon-only Button cannot be used without an accessible name.
* F8: The container is as wide as its content by default.
* F9: The container can be set to fill the width available to it.
* F10: Variants, sizes and shape look the same on web, iOS and Android.

## States

* S1: Default.
* S2: Hover, only on devices with a pointer that can hover.
* S3: Focus.
* S4: Pressed, using the platform's own press feedback on iOS and Android.
* S5: Disabled.
* S6: Loading.

## Behaviour

* B1: A label too long for the container wraps onto more lines and is never truncated.
* B2: The container grows taller to fit a wrapped label.
* B3: While loading, the spinner replaces the label and icon.
* B4: The container stays the same size when loading starts and ends.
* B5: Pressing a Button that is loading does nothing.
* B6: Pressing a disabled Button does nothing.
* B7: An icon-only Button shows its accessible name in a tooltip on hover and on keyboard focus.
* [open] B8: Under reduced motion, the spinner stops rotating and fades in and out instead.

## Content

* [open] C1: The loading announcement reads "Loading".

## Accessibility

* A1: While loading, the Button keeps its accessible name, even though the label is hidden.
* A2: Button announces that it is loading when loading starts.
* A3: A Button that has focus when loading starts keeps it.
* A4: A disabled Button can still receive focus. On web it sets `aria-disabled="true"`, not the `disabled` attribute.
* A5: An icon beside a label is hidden from assistive technology.

## Integration

**Composition rules:** none

**Children:** none

**Used in:** none yet

## Ruled out

* **Navigation**: a Button that navigates is announced as the wrong thing. Link's job.
* **A separate Icon button component**: see Design decisions.
* **Icons on both sides**: the Button gets wide, and it's unclear which icon carries the meaning.
* **Danger at every emphasis level, or a quiet danger**: more tokens and choices, and red spreads across the interface.
* **Truncated labels**: people may not be able to read the action.
* **Disabling the Button while loading**: in a browser, it can lose keyboard focus partway through the task.
* **Pressing again to cancel**: surprising on a short action such as saving.
* **A look per platform**: up to three designs to draw and maintain.
* **An inverse version, for now**: no banner or toast needs it yet. Revisit when one does.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| Does Button render the tooltip in B7 itself, or does the screen add it? Rendering it makes Button `composite`. Tooltip doesn't exist yet | Designer | Before icon-only is designed | Open |
| Which new colour tokens does Button need, and in which tier? A `button` set in the Component tier is the house default | Designer | Before variants are drawn in Figma | Open |

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-15: **Actions only** (Scope): screen reader users can trust that a button acts and a link navigates.
* 2026-12-15: **Icon-only is part of Button** (F5): designers have one place to look. The cost is more variants.
* 2026-12-15: **Three sizes** (F3): small is for dense desktop areas such as tables, toolbars and filters.
* 2026-12-15: **Labels wrap** (B1): nothing is lost in translation or at larger text sizes.
* 2026-12-15: **The container keeps its size while loading** (B4): nothing around it moves.
* 2026-12-15: **Disabled Buttons stay focusable** (A4): people can find the Button and learn why it's unavailable.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* Primary: the main action in an area
* Secondary: an action beside a primary, such as Cancel, or an everyday action on its own
* Tertiary: minor or repeated actions, such as Edit in a table row
* Danger: the final step of a destructive action, usually in a dialog

**When not to use:**

* To open a delete confirmation with danger: use secondary or tertiary, and keep danger for the confirming Button
* Small on touch screens: use large
* Icon-only on touch screens with an unfamiliar icon: there is no hover to explain it, so use a label

**Patterns:**

* Use one primary per page, dialog or card. Two compete, and people hesitate.
* Prefer letting people press and then explaining what's missing over disabling the Button. If you do disable it, say why nearby.

**Content:**

* Start the label with a verb that makes sense on its own: "Save changes" or "Delete file", not "OK" or "Yes".

## Gotchas

* Figma can't enforce an icon-only Button's accessible name. Write it in the handoff, or screen reader users won't know what the Button does (F7).

---
