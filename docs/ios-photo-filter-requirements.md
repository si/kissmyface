# Product Requirements: On-Device AI Dating Photo Editor

**Status:** Draft v2
**Author:** Product research (Claude), for Simon Jobling
**Date:** 2026-08-13
**Working name:** *KissMyFace* (placeholder)

## 1. Problem statement

Dating app profile photos are the single biggest driver of match rate, but most
people don't know how to pick or present their best shots. FaceTune
(Lightricks) is the dominant "beauty editor" reference point, but it's a
general-purpose retouching and video-editing suite built for social media —
it has far more surface area than a dating profile needs, it relies on cloud
processing for some AI features, and most of its value is gated behind a
subscription tier.

The opportunity: a **narrow, 100% on-device app that does one job — help
someone choose and lightly enhance the 4-6 photos most likely to get them
right-swipes** — with no cloud dependency, and an explicit stance against
the over-editing that makes dating photos misleading.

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
| AI generation | AI headshot generator (synthetic backgrounds/outfits) | **No** — misrepresentation risk on a dating app; also implies cloud generation |
| Video | Frame-by-frame video retouch (VIP, up to 60s) | **No** — out of scope for MVP |
| Business model | Free tier + subscription, cloud-assisted AI features | **No** — see §4 and §8, this app rejects the cloud dependency entirely |

**Takeaway:** the parts of FaceTune worth keeping are the *subtle,
correction-oriented* tools (skin, blemishes, eye bags, teeth) — all things
Apple's on-device Vision/Core ML stack can do without a server. Everything
that reshapes identity, generates synthetic content, or requires cloud
inference is cut, both on ethical grounds and because it would reintroduce
the server cost and connectivity dependency this product is deliberately
avoiding.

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

## 4. Positioning / USP: honesty by design

This is the headline differentiator, not a footnote:

- **100% on-device, always.** No account, no login, no server round-trip, no
  data transfer for core functionality. This is a hard product constraint,
  not an MVP shortcut — see §8.1. It's also a practical win for the person
  building this: no inference/hosting bill to run as usage grows, and it
  works fully offline (useful on holiday, on a train, on patchy signal —
  no burning mobile data to "let AI pick your best photo").
- **Full user control.** Nothing the user creates leaves their device unless
  they explicitly export/share it. There's no cloud copy of their dating
  photos sitting on a third-party server.
- **Honest by default, not just "safe."** Where FaceTune's business model
  rewards adding more transformative tools (reshape, filters, AI-generated
  headshots), this app's guardrails against those tools *are* the pitch:
  "the anti-catfish photo app" — it helps you look like the best, most
  genuine version of your actual self, never a synthetic one. That framing
  also does double duty on App Store policy risk (§8.2) and on the
  well-evidenced finding that over-edited photos perform worse.
- **On-device moderation reinforces the promise** (§8.2–8.3): the app can
  credibly claim "we don't just discourage faking it, we technically prevent
  the worst of it" — nudity/explicit-content blocking and hard (not just
  advisory) caps on how far a slider can go, all computed locally.

## 5. Target user & use case

- Someone building or refreshing a dating app profile (Hinge, Tinder, Bumble,
  etc.) who has a camera roll of candidate photos and wants help picking and
  lightly polishing the best set.
- Not a professional photographer or heavy social-media poster — one clear
  workflow, not a general editing suite.

## 6. MVP functional requirements

### 6.1 Photo intake & culling
- FR1: Import multiple photos from the camera roll (multi-select, `PHPicker`).
- FR2: Auto-score each photo on-device for: face visibility/eye state
  (open eyes, not mid-blink), sharpness/blur, exposure, resolution, single
  person vs. group ambiguity (is the user clearly identifiable?), and
  face:frame ratio (headshot vs. full body).
- FR3: **Burst/near-duplicate resolution.** Detect Photos-library bursts
  (`PHAssetResourceType` burst identifiers) and Live Photo frame sequences,
  and near-duplicate groups taken seconds apart. Score every frame in a
  burst on the same criteria as FR2 (eyes open, smile, sharpness, framing)
  and surface the single best real frame per moment. This is the app's
  main "AI enhancement" for authenticity purposes: it only ever *selects*
  among frames the user actually captured — it never invents or blends
  pixels that weren't in a real shot, which is the deliberate alternative
  to generative "fixing" of a bad photo.
- FR4: Surface a ranked shortlist (target: 4-6) with the reason each photo
  was ranked where it was (e.g., "sharp, good light, clear solo face").
- FR5: Let the user override ranking/order manually (drag to reorder,
  exclude/include).

### 6.2 Set composition guidance
- FR6: Classify each candidate photo by type (solo face / half-body /
  full-body / activity or hobby / group / social).
- FR7: Warn when the selected set lacks variety (e.g., "all 6 are close-up
  selfies") or over-represents group shots.
- FR8: Warn when a group photo is included but the user isn't clearly the
  most prominent/identifiable person (uses on-device face count + framing
  heuristics, not just "a group shot exists").
- FR9: Recommend which photo should be first (primary), based on the scoring
  in FR2 plus "clear face, good light" weighting.

### 6.3 Subtle, capped enhancement
- FR10: Auto light-correction: exposure, white balance, and shadow/highlight
  recovery — corrective, not stylistic.
- FR11: Skin smoothing, blemish heal, under-eye conceal, teeth whitening —
  each on a **hard-capped slider** (e.g., 0-40% of FaceTune's typical
  range, enforced as an actual ceiling the UI cannot exceed, not just a
  suggestion). No face/body reshape, no makeup filters, no stylized
  "beauty filter" looks — these are not present anywhere in the app, not
  just hidden behind a paywall.
- FR12: Background cleanup (declutter/blur) is optional and off by default —
  evaluate for post-MVP, not required for v1.
- FR13: Live before/after comparison (swipe or hold-to-compare).
- FR14: "Looks edited" guardrail: since sliders are already hard-capped
  (FR11), this becomes a softer nudge at the upper end of the allowed
  range — a short reminder referencing match-rate research ("Heavily
  edited photos tend to get fewer matches and worse first dates").

### 6.4 On-device moderation
- FR15: Run Apple's on-device **Sensitive Content Analysis** (the same
  local classifier family behind Communication Safety / Sensitive Content
  Warning) on any imported photo before it can be edited or exported.
  Explicit/nude content is blocked from processing entirely — nothing is
  uploaded anywhere to make this decision, the check and the refusal both
  happen on-device.
- FR16: Flag (not silently block, since false positives are likely) photos
  where on-device face analysis suggests the primary subject may not be
  the device owner across the whole set — e.g., every "kept" photo shows a
  different face identity with no consistent recurring face. This is a
  soft nudge ("This photo looks different from the others you've kept —
  make sure it's really you") aimed at accidental misselection, not a hard
  gate — it should never claim certainty about identity.
- FR17: Provenance heuristics on import: detect likely screenshots (aspect
  ratio + absence of camera EXIF/lens metadata) or photos-of-screens, and
  gently flag them as "this might not be a photo you took" rather than
  silently including them in the ranked shortlist.

### 6.5 Export
- FR18: Export edited photos back to the camera roll or share sheet, sized
  appropriately for common dating apps (no dating-app API integration in
  MVP — user still uploads manually in Hinge/Tinder/Bumble).
- FR19: No watermarking of the user's own photos; EXIF/location metadata is
  stripped on export by default (privacy default, not just a nice-to-have —
  dating profile photos are routinely screenshotted and reverse-searched).

## 7. Explicitly out of scope

- Face/body reshape, slimming, or proportion changes.
- Synthetic/generative content: AI headshots, background replacement,
  outfit changes, or anything that shows the person somewhere they weren't.
- Video editing.
- Social feed, sharing, or any multi-user/community feature.
- Any cloud-hosted "swipe on other users' photos" or matching mechanic —
  this is a photo-prep tool, not a dating platform.
- Non-consensual or third-party photo editing (only the device owner's own
  photos, no "improve a photo of someone else").
- **Any server component, ever**, for core functionality — see §8.1. If a
  future feature genuinely cannot run on-device, the answer is "don't ship
  that feature," not "add a server."

## 8. Non-functional requirements

### 8.1 On-device / privacy — hard constraint, not a default

This was an open question in v1 of this document; it is now settled:

- NFR1: All face detection, scoring, and enhancement run on-device using
  Apple's **Vision** framework (`VNDetectFaceLandmarksRequest`,
  `VNDetectFaceRectanglesRequest`, blur/quality heuristics), **Core ML**
  (bundled, quantized models), and the on-device **Sensitive Content
  Analysis** framework for moderation (FR15). No photo, derived score, or
  usage signal leaves the device — ever, not just by default.
- NFR2: **No network permission is requested by the app at all.** This is
  deliberate: it removes any future temptation to "just add one cloud
  feature," keeps the app fully usable offline (flight mode, poor signal,
  travelling without a data plan), and means there is no inference
  infrastructure to host, scale, or pay for as usage grows.
- NFR3: No third-party analytics or crash-reporting SDKs that transmit
  image data or identifiable usage patterns. The App Store privacy
  nutrition label should read "no data collected."
- NFR4: Photos and derived scores are stored only in the app's sandbox;
  nothing is written to shared/cloud storage (iCloud, Photos metadata)
  beyond the user's explicit export action.

### 8.2 Performance
- NFR5: Face scoring for a 6-photo batch should complete in under ~3 seconds
  on an iPhone with a Neural Engine (A14/A-series or newer) — target A17
  Pro/M-series performance profile, degrade gracefully on older devices
  (Vision framework CPU/GPU fallback).
- NFR6: Enhancement preview must update in real time (<100ms) as the user
  drags a slider, matching the "tactile" interaction bar set by Vision
  framework/Neural Engine on-device inference.
- NFR7: Because there is no server to fall back on, on-device model size
  and inference cost are first-class constraints from day one, not a later
  optimization pass — every model choice must run acceptably on a
  mid-range, several-year-old supported device.

### 8.3 Platform
- NFR8: iOS only for MVP (matches the App Store link provided); minimum iOS
  version to be set by required Vision/Core ML/Sensitive Content Analysis
  APIs — target iOS 17+ to get current Vision framework capabilities.
- NFR9: SwiftUI app; PhotoKit for library access; genuinely no server
  backend, not even an optional one.

## 9. Ethical / policy constraints (non-negotiable)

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
- No explicit/nude content generation or editing, full stop — enforced
  technically on-device via FR15, not just by policy text.
- Every enhancement should be describable, in App Store review notes, as
  "correction" (lighting, sharpness, minor blemish/skin smoothing) rather
  than "transformation," to stay clearly inside Guideline 1.1 (safety) and
  reduce misrepresentation/catfishing exposure for the app's own users.
- The moderation features in §6.4 should be documented plainly in-app (a
  short "how we keep this honest" screen) — moderation that's invisible or
  unexplained reads as surveillance; moderation that's disclosed as "this
  runs on your phone, nothing is uploaded, here's what it checks for" reads
  as the product's core promise.

## 10. Success metrics (product, not engineering)

- % of users who complete a full photo-prep session (import → shortlist →
  light edit → export) rather than abandoning.
- Qualitative/survey signal: do users report more matches or more confidence
  in their profile after using the app? (Can't be measured on-device/directly
  without dating-app integration — likely a follow-up survey prompt.)
- Retention proxy: do users return when refreshing their profile (weeks/
  months later) rather than using the app once and deleting it.
- False-positive rate on moderation nudges (FR15-FR17) — since these are
  trust-critical, track (locally, in an on-device-only debug build, never
  shipped as telemetry) how often testers dismiss a flag as wrong.

## 11. Open questions for Simon

1. Monetization: one-time purchase seems the more natural fit now that
   there's no subscription-worthy cloud cost driving a recurring model —
   worth confirming that's the intended direction over a subscription.
2. Should the app integrate with specific dating apps' recommended photo
   dimensions (Hinge/Tinder/Bumble crop ratios) as an explicit export option?
3. How strict should the identity-consistency nudge (FR16) be by default —
   is a soft, dismissible flag the right balance, or should it require
   an explicit confirmation before export?
4. Target platform scope: iOS-only indefinitely, or iOS-first with Android
   later? (Android's on-device ML story, e.g. ML Kit/ NNAPI, is weaker
   for some of the moderation-grade models — worth flagging as a possible
   feature-parity gap if Android is ever in scope.)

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
