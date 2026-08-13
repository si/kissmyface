# Product Requirements: On-Device AI Dating Photo Editor

**Status:** Draft v1
**Author:** Product research (Claude), for Simon Jobling
**Date:** 2026-08-13
**Working name:** *KissMyFace* (placeholder)

## 1. Problem statement

Dating app profile photos are the single biggest driver of match rate, but most
people don't know how to pick or present their best shots. FaceTune
(Lightricks) is the dominant "beauty editor" reference point, but it's a
general-purpose retouching and video-editing suite built for social media —
it has far more surface area than a dating profile needs, it uploads to the
cloud for some features, and (per FaceTune's own subscription model) most of
its value is gated behind a VIP tier.

The opportunity: a **narrow, on-device, privacy-first app that does one job —
help someone choose and lightly enhance the 4-6 photos most likely to get
them right-swipes** — without the bloat, subscription paywalls, or
over-editing risk of a general beauty app.

## 2. Competitive audit: what FaceTune actually does

Source: FaceTune App Store listing (id1149994032), facetuneapp.com feature
pages, and third-party reviews (Aug 2026).

| Category | FaceTune feature | Keep for dating MVP? |
|---|---|---|
| Retouch | Skin smoothing (adjustable, AI-preserves texture) | Yes — capped, subtle |
| Retouch | Heal tool (blemish removal) | Yes — auto, capped |
| Retouch | Conceal (under-eye) | Yes — auto, capped |
| Retouch | Teeth whitening | Yes — auto, capped |
| Reshape | Face/body reshape, eyebrow/lip/hair thinning-thickening | **No** — identity-altering, catfishing risk |
| Reshape | Airbrush tan, body skin smoothing | **No** — out of scope, body-image risk |
| Filters | One-tap AI beauty filters, makeup filters, eye lighting | **No** — "obvious filter" look hurts match rate (see §3) |
| AI generation | AI headshot generator (synthetic backgrounds/outfits) | **No** — misrepresentation risk on a dating app |
| Video | Frame-by-frame video retouch (VIP, up to 60s) | **No** — out of scope for MVP |
| Business model | Free tier + VIP subscription, cloud-assisted AI features | Partial — see §7 |

**Takeaway:** the parts of FaceTune worth keeping are the *subtle, correction-oriented*
tools (skin, blemishes, eye bags, teeth). Everything that reshapes identity,
generates synthetic content, or produces an "obviously filtered" look is a
liability for a dating use case and should be deliberately left out — this is
the core simplification.

## 3. Why "simplify for dating" is a real product thesis, not just less UI

Research on dating profile performance (Shotkit, eharmony, Facetune's own
dating-photo blog, tinderprofile.ai, 2026):

- Heavily filtered / obviously-edited photos **decrease** match rates and lead
  to worse first dates — matches feel misled when reality doesn't match the
  photo.
- The primary photo should be a clear face+shoulders shot; natural light
  (golden hour) outperforms harsh/flash lighting.
- Photo *sets*, not single photos, matter: 4-6 photos showing variety (solo
  face, full body, activity/hobby, social) outperform photo dumps or
  all-selfie sets. Sports/activity photos perform ~75% better than generic
  photos.
- Six selfies in a row reads as "no friends"; group photos where it's unclear
  which person is the profile owner actively hurt conversion.
- Low-resolution, blurry, or very old/outdated photos underperform.

So the highest-leverage product isn't a stronger retouch brush — it's **photo
selection, ordering, and light quality-correction guidance**, with retouching
capped deliberately below the threshold where edits look fake. This reframes
the app from "FaceTune, but simpler UI" to "a curator + subtle-correction
tool, not a transformation tool."

## 4. Target user & use case

- Someone building or refreshing a dating app profile (Hinge, Tinder, Bumble,
  etc.) who has a camera roll of candidate photos and wants help picking and
  lightly polishing the best set.
- Not a professional photographer or heavy social-media poster — one clear
  workflow, not a general editing suite.

## 5. MVP functional requirements

### 5.1 Photo intake & culling
- FR1: Import multiple photos from the camera roll (multi-select, `PHPicker`).
- FR2: Auto-score each photo on-device for: face visibility/eye state
  (open eyes, not mid-blink), sharpness/blur, exposure, resolution, single
  person vs. group ambiguity (is the user clearly identifiable?), and
  face:frame ratio (headshot vs. full body).
- FR3: Auto-detect and flag near-duplicate bursts, keeping the best of each
  burst.
- FR4: Surface a ranked shortlist (target: 4-6) with the reason each photo
  was ranked where it was (e.g., "sharp, good light, clear solo face").
- FR5: Let the user override ranking/order manually (drag to reorder,
  exclude/include).

### 5.2 Set composition guidance
- FR6: Classify each candidate photo by type (solo face / half-body /
  full-body / activity or hobby / group / social).
- FR7: Warn when the selected set lacks variety (e.g., "all 6 are close-up
  selfies") or over-represents group shots.
- FR8: Warn when a group photo is included but the user isn't clearly the
  most prominent/identifiable person (uses on-device face count + framing
  heuristics, not just "a group shot exists").
- FR9: Recommend which photo should be first (primary), based on the scoring
  in FR2 plus "clear face, good light" weighting.

### 5.3 Subtle, capped enhancement
- FR10: Auto light-correction: exposure, white balance, and shadow/highlight
  recovery — corrective, not stylistic.
- FR11: Skin smoothing, blemish heal, under-eye conceal, teeth whitening —
  each on a **bounded slider** (e.g., 0-40% of FaceTune's typical range) so
  the maximum achievable edit still looks natural. No face/body reshape,
  no makeup filters, no stylized "beauty filter" looks.
- FR12: Background cleanup (declutter/blur) is optional and off by default —
  evaluate for post-MVP, not required for v1.
- FR13: Live before/after comparison (swipe or hold-to-compare).
- FR14: "Looks edited" guardrail: if a user pushes any slider near its
  (already-capped) max, show a soft warning referencing match-rate research
  ("Heavily edited photos tend to get fewer matches and worse first dates").

### 5.4 Export
- FR15: Export edited photos back to the camera roll or share sheet, sized
  appropriately for common dating apps (no dating-app API integration in
  MVP — user still uploads manually in Hinge/Tinder/Bumble).
- FR16: No watermarking of the user's own photos; EXIF/location metadata is
  stripped on export by default (privacy default, not just a nice-to-have —
  dating profile photos are routinely screenshotted and reverse-searched).

## 6. Explicitly out of scope for MVP

- Face/body reshape, slimming, or proportion changes.
- Synthetic/generative content: AI headshots, background replacement,
  outfit changes, or anything that shows the person somewhere they weren't.
- Video editing.
- Social feed, sharing, or any multi-user/community feature.
- Any cloud-hosted "swipe on other users' photos" or matching mechanic —
  this is a photo-prep tool, not a dating platform.
- Non-consensual or third-party photo editing (only the device owner's own
  photos, no "improve a photo of someone else").

## 7. Non-functional requirements

### 7.1 On-device / privacy
- NFR1: All face detection, scoring, and enhancement must run on-device
  using Apple's **Vision** framework (`VNDetectFaceLandmarksRequest`,
  `VNDetectFaceRectanglesRequest`, blur/quality heuristics) and **Core ML**
  (bundled, quantized models) — no photo or derived data leaves the device
  by default.
- NFR2: No network permission required for core functionality. If any
  optional cloud feature is added later (e.g., a heavier model), it must be
  explicit opt-in, per-photo, clearly labeled.
- NFR3: No third-party analytics SDKs that transmit image data or
  identifiable usage patterns; standard App Store-required privacy
  nutrition label must reflect "no data collected" for photos.
- NFR4: Photos and derived scores are stored only in the app's sandbox;
  nothing is written to shared/cloud storage (iCloud, Photos metadata)
  beyond the user's explicit export action.

### 7.2 Performance
- NFR5: Face scoring for a 6-photo batch should complete in under ~3 seconds
  on an iPhone with a Neural Engine (A14/A-series or newer) — target A17
  Pro/M-series performance profile, degrade gracefully on older devices
  (Vision framework CPU/GPU fallback).
- NFR6: Enhancement preview must update in real time (<100ms) as the user
  drags a slider, matching the "tactile" interaction bar set by Vision
  framework/Neural Engine on-device inference.

### 7.3 Platform
- NFR7: iOS only for MVP (matches the App Store link provided); minimum iOS
  version to be set by required Vision/Core ML APIs — target iOS 17+ to get
  current Vision framework capabilities.
- NFR8: SwiftUI app; PhotoKit for library access; no server backend required
  for MVP.

## 8. Ethical / policy constraints (non-negotiable)

These follow directly from 2026 App Store enforcement trends (Apple has been
pulling "nudify"/deepfake apps and facing regulatory pressure, e.g. San
Francisco's demand for a crackdown) and from dating-platform policy (Tinder
Community Guideline Rule 11 bans posting others' images / misrepresenting
identity):

- No feature may alter a person's fundamental appearance (face shape, body
  shape, skin tone/race-adjacent features, age) — this is what separates
  "AI that shows the person who already exists more clearly" from "AI that
  invents a person who doesn't," which is the line reviewers and dating
  platforms actually police.
- No generation of images of people who weren't in the original photo, and
  no editing of photos containing people other than the app's own user
  (avoid becoming a vector for non-consensual editing of others).
- No explicit/nude content generation or editing, full stop — this is an
  App Store rejection and legal risk category regardless of framing.
- Every enhancement should be describable, in App Store review notes, as
  "correction" (lighting, sharpness, minor blemish/skin smoothing) rather
  than "transformation," to stay clearly inside Guideline 1.1 (safety) and
  reduce misrepresentation/catfishing exposure for the app's own users.

## 9. Success metrics (product, not engineering)

- % of users who complete a full photo-prep session (import → shortlist →
  light edit → export) rather than abandoning.
- Qualitative/survey signal: do users report more matches or more confidence
  in their profile after using the app? (Can't be measured on-device/directly
  without dating-app integration — likely a follow-up survey prompt.)
- Retention proxy: do users return when refreshing their profile (weeks/
  months later) rather than using the app once and deleting it.

## 10. Open questions for Simon

1. Monetization: one-time purchase, or is a lightweight subscription
   acceptable (FaceTune's model), given the "simpler than FaceTune" pitch?
2. Should the app integrate with specific dating apps' recommended photo
   dimensions (Hinge/Tinder/Bumble crop ratios) as an explicit export option?
3. Is any cloud/server component acceptable later (e.g., an opt-in "AI
   picks your best photo" model too large to ship on-device), or should the
   product stay 100% on-device as a hard constraint/marketing point?
4. Target platform scope: iOS-only indefinitely, or iOS-first with Android
   later?

## Sources

- [Facetune: Photo & Video Editor — App Store](https://apps.apple.com/us/app/facetune-photo-video-editor/id1149994032)
- [Facetune App Review: Features, Pros & Cons](https://www.revoyant.com/blog/facetune-app)
- [Facetune — official feature pages](https://www.facetuneapp.com/)
- [AI Face & Body Reshape — Facetune](https://www.facetuneapp.com/features/reshape-photo)
- [Free Beauty Filters App — Facetune](https://www.facetuneapp.com/features/beauty-filters)
- [How to take good pictures for dating apps — Facetune blog](https://www.facetuneapp.com/blog/dating-photography)
- [How to Get the Best Dating Profile Photo — Shotkit](https://shotkit.com/dating-profile-photo/)
- [Dating App Photos: The 2026 Guide — tinderprofile.ai](https://tinderprofile.ai/blog/dating-app-photos/)
- [Let Your Dating Profile Pictures Do the Hard Work — eharmony](https://www.eharmony.com/dating-advice/dating/dating-profile-pictures/)
- [On-Device ML iOS: Build Privacy-First AI Apps in 2026 — Medium](https://medium.com/@iniyarajan/on-device-ml-ios-build-privacy-first-ai-apps-in-2026-87b7e9afa95d)
- [Vision Framework in Swift for iOS Development (2026) — Bitcot](https://www.bitcot.com/vision-framework-in-swift-for-ios-development/)
- [Apple Vision Framework: On-Device CV Most Devs Skip](https://blakecrosley.com/blog/vision-framework-built-in)
- [Apple purges AI 'nudify' apps from App Store — MacDailyNews](https://macdailynews.com/2026/07/20/apple-purges-ai-nudify-apps-from-app-store-after-san-francisco-demands-crackdown-on-non-consensual-deepfakes/)
- [Can You Use AI Photos on Dating Apps? The 2026 Rules — datingimagepro.com](https://datingimagepro.com/blog/can-you-use-ai-photos-on-dating-apps)
