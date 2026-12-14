---
name: Lavender Wedding Invitation
description: Lavender paper, illustrated cats, and a folding envelope lead into the wedding details.
colors:
  wine: "#6b1a2c"
  ink: "#4a1020"
  accent: "#7d1f35"
  velvet: "#6e1b2f"
  violet: "#9a3349"
  light: "#f8ecee"
  paper: "#fcf8f3"
  line: "#dfbcc2"
  cream: "#f6efe6"
  gold: "#b0894a"
typography:
  display:
    fontFamily: "Bodoni MT, Iowan Old Style, Georgia, serif"
    fontSize: "clamp(36px,10.5vw,45px)"
    fontWeight: 400
    lineHeight: 1.04
  heading:
    fontFamily: "Bodoni MT, Iowan Old Style, Georgia, serif"
    fontSize: "20px"
    fontWeight: 700
    letterSpacing: ".03em"
  body:
    fontFamily: "system-ui, sans-serif"
    fontSize: "1rem"
    lineHeight: 1.6
  label:
    fontFamily: "system-ui, sans-serif"
    fontSize: ".875rem"
components:
  primary-action:
    backgroundColor: "{colors.accent}"
    textColor: "#ffffff"
    rounded: "999px"
    padding: ".55rem 1.4rem"
---

# Lavender Wedding Invitation

## Overview

The invitation opens like a piece of stationery. Watercolour lavender hydrangea sprays (owner-licensed art in `flowers/`, recoloured to wine) frame the cover and hero. Two replaceable, overlapping photo prints sit inside the envelope. The original cat pair appears in the seal, fallback envelope illustrations, and placeholder gallery.

## Colors

Burgundy (#6b1a2c) grained paper carries off-white (#f6efe6) text. Deep wine cards (#4a1020) sit on it with cream text; light surfaces (cover card, calendar, guestbook, dialogs) keep wine text. Gold marks ornaments, the wax seal, and gift sparkles. Rose-wine hydrangeas replace the earlier lavender.

## Typography

Use the high-contrast serif for names and small uppercase section titles (20px, bold, 0.03em tracking) and the system family for prose, form fields, and controls. In the ceremony & reception card, the serif carries all content (dates, 12-hour times, venues, countdown numerals) and small tracked system-font caps (11-12px, 600 weight, ~0.18em, cream ≥90%) are the single label voice: event eyebrows, countdown units, and pill buttons.

## Layout

The invitation is a single 480px column (900px from 768px) following the Minimalism reference's proportions: a "Save the date" header, the 283:328 envelope, then ceremony, gallery, reception, venues, dress code, schedule, guestbook, and gift sections. Info cards span 88% (max 420px, 560px on wide screens) with 10-13px corners, and hydrangea sprays float at their edges.

## Elevation & Depth

The cover and envelope cast soft downward shadows. The flap unfolds before the two prints clear the envelope in succession; the static state shows both prints already in place. After opening, the prints float vertically by eight pixels on 6.5s and 7s cycles. The envelope follows a 283:328 frame with the pocket starting 42.7% down. Hydrangea sprays float 8px on 5-6.5s cycles; stars and petals drift on the cover and hero. The gallery is a 3D coverflow with 1.1s transitions. The schedule line draws in on first view. The gift box bobs and sparkles; on hover or focus it pops while confetti and decorations fly up. Motion pauses offscreen, behind dialogs, or when the tab is hidden, and respects reduced-motion settings without adding visible controls.

## Components

Information cards, a 3D coverflow gallery with a full-screen thumbnail viewer, a heart-marked calendar, a four-unit fixed-width countdown, framed ceremony and reception modules (stacked on phones, side by side from 768px) with "View map" pills that scroll to each venue map, an "Add to calendar" disclosure offering one .ics per event, a timeline with line icons, a white guestbook card with a wish-suggestion button, an animated gift box that opens a bottom-sheet dialog, and a spinning music disc shown only when music is configured.

## Do's and Don'ts

- **Do** keep the opening sequence focused on the envelope.
- **Don't** reuse the reference's art, photos, branding, or music.
