# IMAGE_PROMPTS.md

**Client:** Family Hearing Practice, Flower Mound, TX
**Landing page:** Better Hearing Health
**Step:** 4B, image prompts for the placeholders in `index.html` (Step 4A draft)
**Prepared:** November 27, 2026

This file covers the eight image slots in the draft. The Hero has a user-selected group image, the Founder profile uses the user-approved clinic-site headshot, and four additional audiologist cards use clinic-site headshots. Hearing aid care and the optional clinic exterior remain placeholders. The Signs, Evaluation, Reviews, FAQ, booking panel and request form sections have no placeholders by design, so they have no prompts here.

> **Keep this file in sync.** If Step 5 changes a section's layout, crop or visual purpose, update that section's entry here, including the composition notes, prompts and recommendation. Don't leave it stale.

---

## Summary

| Placeholder | Section | Source type | Recommended option | AI use |
|---|---|---|---|---|
| IMG-HERO-01 | Hero | User-supplied hosted group image | Full-frame image at its natural aspect ratio | User selected this asset |
| IMG-HEARINGAID-01 | Hearing aid care | AI-generated lifestyle/editorial image appropriate | Option 1: Fitting close-up | ✅ Allowed, the device must be accurate |
| IMG-PROVIDER-01 | Founder profile | User-approved clinic-site headshot | Use original portrait at natural aspect ratio | Use the supplied real portrait |
| IMG-CLINIC-01 | Location (optional) | Real clinic/GBP image preferred | Option 1: Entrance approach | ❌ No AI. Remove the placeholder if no real photo exists |

---

## Shared visual direction (applies to every prompt)

These rules come from DESIGN_SYSTEM.md and CONTENT_DIRECTION.md.

- **Style:** Warm, editorial healthcare photography. It should look natural and documentary-like, with nothing polished to the point of stock. People look engaged and at ease, with realistic, unexaggerated expressions.
- **Setting:** A calm private consultation room, not a hospital. Warm wood, soft neutral walls, a plant or framed abstract art, a tidy desk. Equipment is minimal and plausible.
- **Light:** Soft natural window light, usually from the side, with gentle shadows and warm white balance (about 4500–5000K).
- **Color mood:** Warm neutrals (cream, oatmeal, walnut) with muted blue accents that echo the brand blue #197FC4, for example a blue knit sweater or a blue-grey chair. Warm brown tones can sit in the background. Avoid saturated teal and stark white.
- **Camera feel:** Full-frame look with a 35–50 mm lens, about f/2.8. Shallow, natural depth of field and a slight film-like tonal softness.
- **People:** Patients are usually in their late 50s to 70s, the page's core audience. Caregivers are adult children in their 40s–50s. Audiologists are in their 30s–40s and wear business-casual clothing with no scrubs, white coat, name badge or lanyard text. Audiologists are shown as generic professionals and must never imply a specific Family Hearing Practice staff member.
- **Wardrobe:** Solid colors or subtle textures, with no logos or printed text.

**Global negative prompt (append to every AI prompt):**
`no text, no logos, no brand names, no watermarks, no readable screens, no name badges, no white lab coat, no scrubs, no stethoscope, no hospital bed, no sterile blue-white lighting, no exaggerated smiles, no thumbs up, no looking at camera, no distorted hands, no extra fingers, no warped ears, no malformed hearing aids, no duplicated devices, no plastic skin, no oversaturated colors, no fisheye distortion`

**Review checklist for every AI output:**
- Hands and fingers are correct.
- Ears are anatomically correct.
- Any hearing aid sits behind the ear, with a thin wire or tube running over the top of the ear into the canal and a small dome inside it. There are no floating parts.
- Screens are blank or show only abstract shapes.
- No one resembles the real clinicians, especially Dr. Allison Liberio.

---

## IMG-HERO-01 - Hero

### Current user-selected image

The user explicitly requested this image for the Hero on December 4, 2026.

- Source — https://files.leadconnectorhq.com/file/6b12dac39ae4244c85380cdc/team-photo.jpg
- Intrinsic dimensions — 1402 × 1122 px.
- Desktop and mobile — show the complete frame at its natural aspect ratio. Keep all four people and the practice sign visible.
- Placement — vertically centered right column within the navy editorial Hero on desktop, after copy, booking, and Google proof in the stacked layout. Use a 24 px corner radius on larger screens and 16 px on mobile.
- Alt text — “Group portrait outside Family Hearing Practice.”
- Visual role — introduce the practice visually alongside the evaluation message. The copy explains the appointment.
- State — Hero image and complete section approved and locked December 5, 2026.

This replaces the provisional hearing-test photograph and earlier Hero scene prompts. Use the supplied URL directly so the image resolves when the HTML is pasted into the page builder.

---

## IMG-HEARINGAID-01 - Hearing aid care

### Current Step 5 status
On December 7, 2026, the user approved a compact content-led treatment that removes the oversized IMG-HEARINGAID-01 placeholder. No replacement image is required for this implementation. The fitting-photo concepts below are retained as optional future directions, subject to user review.

### Optional image purpose
The image has to show that hearing aid care is hands-on, personal and ongoing: fitting, fine-tuning and help using the devices. Per DESIGN_SYSTEM.md, the image is secondary to the explanation and should only be used if it illustrates fit, use or adjustment. Any pictured device must accurately match what the copy discusses, which is behind-the-ear and receiver-in-canal styles. It also supports the existing-wearer callout, the idea that you can get help with the devices you have.

### Recommended source type
**AI-generated lifestyle/editorial image appropriate.** A real fitting photo from the clinic would also work. Avoid manufacturer marketing images, which have visible branding and need rights checks.

### Recommended composition
- **Orientation:** Generate at 4:5 portrait (about 1600 × 2000 px) for desktop, where the image stays in view as the visitor scrolls the left column. Mobile uses a centered 3:2 landscape crop, so the key action (the hands, the ear and the device) must sit in the vertical center of the frame.
- **Subject placement:** The patient's ear and the audiologist's hands are in the center. The patient's face is visible in profile or three-quarter view.
- **Negative space:** None is needed for text. Keep the top and bottom quarters simple, such as soft background or shoulders, because the mobile crop removes them.
- **Crop considerations:** The device must be large enough to read at mobile size, so it should not be a tiny speck. Avoid a crop so tight that it looks like a clinical procedure.
- **Desktop/mobile:** On desktop the image is about 430 px wide, shown portrait. On mobile it's about 350 px wide in landscape and appears before the section copy.

### Option 1 - Fitting close-up
Warm editorial healthcare photograph, 4:5 portrait. A medium close-up in a calm audiology consultation room with soft daylight from the right and a blurred cream-and-walnut background. A man in his late 60s with short grey hair, in a soft navy crewneck sweater, sits in three-quarter profile facing slightly left with a relaxed, patient expression. An audiologist's hands, a woman in her 30s in a muted blue sleeve, carefully seat a small, discreet, skin-toned receiver-in-canal hearing aid behind his right ear. The thin clear wire runs over the top of his ear, and the small dome enters the ear canal. The device is anatomically correct, single, with no logo. Her face is partly visible at the frame edge and soft. Composition centers on the ear, device and hands in the middle of the frame. The top of the frame shows soft background and the top of his head; the bottom shows his sweater shoulder. 85 mm lens look at f/2.8, focus on the device and ear with a soft falloff. Natural skin texture, warm neutral palette with muted blue accents, realistic and gentle. Professional healthcare advertising, not stock. [Append global negative prompt.]

### Option 2 - Setting up the phone app
Warm, candid editorial photograph, 4:5 portrait. A woman in her early 70s with shoulder-length silver hair, in a warm rust cardigan, sits at a wooden consultation table beside an audiologist, a man in his late 30s in a light blue oxford shirt. Both look down at her smartphone, which she holds while he points to the screen. The screen is blank or shows simple abstract shapes, with nothing readable. A discreet receiver-in-canal hearing aid is visible behind her near ear, the thin wire running over the top of the ear. Her expression is engaged and pleased, as if it just clicked, with no exaggerated grin. Soft natural window light, a cream wall and a potted plant blurred in the background. Both figures sit in the vertical center of the frame, with simple background above and the table edge below. 50 mm lens look at f/2.8, focus on her face and hands, with the audiologist slightly soft. Warm color grading, realistic textures, documentary-style healthcare editorial. [Append global negative prompt.]

### Option 3 - Back in the conversation (outcome)
Natural, warm lifestyle photograph, 4:5 portrait. A home dining table in the early evening, with warm lamp light mixed with soft window light and plates and water glasses softly blurred. A man in his mid-60s in a casual chambray shirt leans in toward someone just out of frame, attentive, listening and laughing quietly mid-conversation. A small, discreet receiver-in-canal hearing aid is visible behind his near ear, correctly worn with a thin wire over the top of the ear. A blurred adult family member's shoulder and hand gesture appear in the foreground edge. His face and ear are in the vertical center of the frame. The image conveys an everyday conversation across a dinner table, which is the outcome hearing aid care supports. 50 mm lens look at f/2.0 with shallow depth of field. Warm amber and muted blue palette, realistic, understated and unposed. No exaggerated happiness. [Append global negative prompt.]

### Recommended option
**Option 1 - Fitting close-up.** DESIGN_SYSTEM.md asks for an image that illustrates fit, use or adjustment, and this is the clearest depiction of personalized fitting and fine-tuning. Its centered composition also survives the 3:2 mobile crop. **Option 2** is an equally valid alternative. It mirrors the James Kluth review (app setup after a phone change) and the "education and ongoing support" step. Option 3 is the most emotional but shows an outcome rather than the care, so it fits this section less well. Hold it in reserve if Step 5 adds a lifestyle moment elsewhere.

### Real-image note
Either real or AI works here. If the clinic can supply a genuine fitting photo, use it. In any AI output, check the device carefully. AI often draws hearing aids as earbuds or floating shapes, which would contradict the copy and look fake to existing wearers.

---

## IMG-PROVIDER-01 - Founder profile

### Approved asset and visual role

The user approved the existing clinic-site headshot for “Meet Dr. Allison Liberio” on December 5, 2026. It identifies the founder visually and supports the profile’s practice-level credibility immediately after Evaluation.

- Source page — https://familyhearingpractice.com/about-us/
- Source image — https://familyhearingpractice.com/wp-content/uploads/2026/06/New-headshot.jpg
- Intrinsic dimensions — 933 × 1200 px.
- Desktop — full portrait, maximum 300 px wide, to the left of the profile.
- Stacked layout — full portrait, maximum 240 px wide, after the name and role and before the biography.
- Image treatment — natural aspect ratio, 18 px corners, full face and headroom preserved.
- Alt text — “Dr. Allison Liberio.”
- Loading — lazy-load this below-fold image with explicit dimensions.
- State — founder profile and team cards approved and locked December 7, 2026.

Use the hosted source directly for page-builder compatibility. This entry replaces the earlier placeholder and headshot-editing options. Preserve the original portrait.

---

## Additional audiologist headshots

The user requested the other audiologists’ cards on December 7, 2026. The following sources were verified on the current clinic About page.

| Card | Source image | Intrinsic size |
|---|---|---|
| Dr. Cristina Reddy | https://familyhearingpractice.com/wp-content/uploads/2026/08/Cristiana-Headshot-1.jpg | 1024 × 1280 |
| Scott O’Leary | https://familyhearingpractice.com/wp-content/uploads/2026/06/Scotts-Headshot.jpg | 1000 × 1205 |
| Dr. Rachel Frederick | https://familyhearingpractice.com/wp-content/uploads/2026/06/Rachels-Headshot.jpg | 855 × 1200 |
| Dr. Sara Ennis | https://familyhearingpractice.com/wp-content/uploads/2026/08/Sara-Headshot-1.jpg | 1024 × 1280 |

Use real headshots from these URLs, with explicit source dimensions, lazy loading, and each clinician’s name as alt text. Display at a 4:5 ratio with object-fit cover and a center/20% focal point. Desktop portraits are 128 × 160 px, and mobile portraits are 84 × 105 px. Check every face at both sizes. The expanded profile layout was approved and locked December 7, 2026.

---

## IMG-CLINIC-01 - Location (optional, removed in Step 5)

### Placeholder purpose
The image should help visitors recognize the Flower Mound office when they arrive, confirming they're booking the right place and reducing first-visit anxiety. PAGE_STRATEGY.md marks it as optional: the map and "Get Directions" are enough on their own. It only earns its place if it is genuinely the office at 4491 Long Prairie Rd #400.

### Recommended source type
**Real clinic/GBP image preferred.**

**REAL CLINIC / GBP IMAGE PREFERRED.** An AI-generated building would show visitors the wrong entrance, which is worse than no image. If no authorized real photo is available, **remove this placeholder** and let the map carry the section. Do not substitute AI or stock.

### Recommended composition
- **Orientation:** 3:2 landscape (about 1500 × 1000 px minimum) on all screen sizes.
- **Subject placement:** The entrance or door with its suite signage in the middle third, so the visitor recognizes where to walk in.
- **Negative space:** None is needed for text. Include enough surroundings (walkway, parking edge) to give context.
- **Crop considerations:** Keep any signage legible at about 380 px display width. Avoid identifiable people and readable license plates.
- **Desktop/mobile:** The image sits inside the location info card, about 380–420 px wide on desktop and full width on mobile. Use one image only.

> For real photography, the "no visible text" rule doesn't apply to the building's own signage. The suite number and practice sign are the point of this image.

### Option 1 - Entrance approach (photographer brief)
A real photograph of the Family Hearing Practice entrance at 4491 Long Prairie Rd #400, Flower Mound, TX, taken from where a first-time patient would approach on foot from the parking area. 3:2 landscape at eye level (about 1.6 m), with a 28–35 mm lens equivalent and the verticals kept straight. Frame the entry door and any Family Hearing Practice or suite #400 signage in the middle third, with a slice of walkway in the foreground and some building facade for context. Shoot on a clear day in soft morning or late-afternoon light, avoiding harsh midday shadows. Keep the frame free of people, or have no one identifiable. No readable vehicle plates. Natural color with a slight warm grade, and no heavy HDR.

### Option 2 - Door and suite signage detail (photographer brief)
A real, closer photograph of the office door with the practice name or suite #400 signage clearly legible. 3:2 landscape, straight-on or at a slight angle, with the signage sharp and centered. Include a little of the surrounding wall or door frame so it reads as an entrance rather than a sign close-up. Use even, soft daylight or the building's own entry lighting, and avoid glare on glass by angling slightly or using a polarizer. This works best if the building has several suites and visitors need to find #400 specifically. Natural, true-to-life color.

### Option 3 - Use an existing Google Business Profile photo (selection and crop brief)
Review the Flower Mound Google Business Profile photos and pick an owner-uploaded photo that clearly shows the building exterior or entrance. Confirm the clinic owns it and authorizes reuse; customer-uploaded photos need permission. Crop to 3:2 landscape with the entrance in the middle third, straighten the verticals, lightly correct exposure and white balance, and don't alter any building details. Discard images that are low-resolution (under about 1200 px wide), heavily filtered or out of date, for example showing old signage. If no suitable GBP photo exists, use Option 1 or remove the placeholder.

### Recommended option
**Option 1 - Entrance approach.** It best answers the section's question, "How do I find the door?", and shows context a map pin can't. Use **Option 3** as the quickest stopgap if an owner-uploaded GBP exterior already exists. Choose **Option 2** if the building has multiple suites and the entrance alone is ambiguous.

### Real-image note
**REAL CLINIC / GBP IMAGE PREFERRED.** Only a real photo serves this placeholder's wayfinding purpose. With no authorized real image, delete the `IMG-CLINIC-01` figure from `index.html`. The info card and map are already complete without it.

---

## Open items for the client and Step 5

1. Ask the clinic for real photos: Dr. Liberio's headshot at high resolution with rights confirmed, the Flower Mound exterior or entrance, and ideally a consented results-review or fitting photo. Real photos would replace AI in the hero and hearing aid sections.
2. If AI images are used in the hero or hearing aid sections, make sure the alt text and nearby copy don't present the people as Family Hearing Practice staff or patients.
3. Decide in Step 5 whether IMG-CLINIC-01 stays or is removed, based on photo availability.
4. Update this file if Step 5 changes any section's crop, layout or visual purpose.


## Reviews visual role

The user approved moving Reviews immediately after the founder/team section on December 7, 2026. It remains text-led, using the existing Google mark and golden star icons with source-backed quotations. The portrait imagery above establishes the practice team, and patient accounts then supply experiential proof. This section needs no new photograph or image prompt.

The user’s subsequent reference calls for a large pale-blue featured quote card, two smaller white cards, and three reviews behind a disclosure. Use typography and a decorative quotation mark for emphasis; keep the established Google and star icons. No new photography is required.

## FAQ visual role

The user approved a typography-led FAQ redesign December 7, 2026. Use hierarchy, quiet rules, and pale-blue open-answer surfaces after the Hearing Aid Care section. No photo or generated artwork is needed.

## Step 5 Location visual update

The user approved removing the oversized exterior-image placeholder December 7, 2026. The supplied OAP map replaces the Google Maps iframe and becomes the primary wayfinding visual, beside a compact information panel. No new clinic photo or AI image is needed. The authentic exterior-photo guidance above remains available for a future user-approved addition.

## Closing booking visual role

The approved December 7, 2026 direction uses navy contrast, welcoming serif typography, and a clear pair of actions after the map. No image or generated artwork is needed in the closing booking panel.

## Approved inline request-form removal

The user explicitly approved removing Request an Appointment December 7, 2026. The final flow is Closing booking → Footer, with Book Appointment and Call Us as the conversion routes. Remove the inline iframe, its dedicated embed loader and unused form styles. Preserve the booking modal, tracking number and locked section content. Use 48 px closing-section bottom space on desktop and 32 px on mobile before Footer. This decision supersedes earlier inline-form retention and form-gap guidance.

## Footer visual role

The user approved retaining the supplied white practice logo against deep navy December 7, 2026. No new photography or generated image is required.

## Practice video posters — December 8, 2026

The four authentic practice-video posters come from the publisher’s playlist, not generated photography. Base https://vid.hellonetcdn.com/vid/tx/southlakehellonation/biz/ with filenames txsolake26_1_vid1_iwd1.jpg through txsolake26_1_vid4_iwd1.jpg. Use each as its matching clip’s poster and thumbnail. Preserve 16:9 framing; use empty alt on thumbnails because their buttons supply the topic names. No new image-generation prompt is required. The initial featured poster is source video 3, matching the hearing evaluation topic. The new section is immediately after the Hero.

Approved order refinement — December 8, 2026: move the practice videos after Evaluation and before Founder/team. The user approved this recommendation to put Signs and the visit explanation ahead of optional video viewing. This supersedes earlier second-section placement instructions. Preserve all existing content, styling, video sources, captions and controls.

## Patient testimonial posters — December 8, 2026

Use the twelve original ReviewTube posters from https://vid.hellonetcdn.com/rt/88813/ corresponding to the public collection’s video entries. Posters identify the actual video subjects visually; no generated imagery or identity claims are needed. Show each full frame in the main 16:9 player (contain), with small cropped previews in the selector. Empty thumbnail alt text avoids repeating the adjacent Patient story number. These are patient video stories from the practice site, separate from written Google reviews. The new composition supersedes the earlier text-only Reviews visual role.

## Approved seven-video testimonial selection — December 8, 2026

The user explicitly selected current patient testimonials 5, 6, 7, 8, 9 and 10 plus Review roundup, removing all other clips and renumbering. Map old story 05→new01, 06→02, 07→03, 08→04, 09→05 and 10→06. Keep Review roundup seventh with its descriptive label. Feature new story01, show choices01–03 initially, and put04–06 plus roundup under Explore 4 more videos. Update the player position counter to seven total and remove excluded URLs/posters from the data and markup. Preserve Google written reviews, practice-video collection, all other sections, navigation, and booking/map integrations. This exact selection supersedes all previous testimonial-count/order instructions.

## Mobile optimization — December 8, 2026

The user authorized mobile optimization of the full page. Preserve section order, all source text/media, the six selected patient stories plus roundup, and desktop presentation. Under 640 px: use a 36–48 px naturally wrapping Hero title; tighten Hero/section spacing; retain readable 14–16 px body/helper text; turn the four practice-topic choices and the three initial testimonial choices into native horizontal swipe rows with visible overflow cues and scrollbars. All selectors remain keyboard-operable, and focused choices scroll into view. Keep the additional patient-video disclosure, full written reviews, FAQ and hearing-aid detail disclosures available. Compact provider cards to 72×90 px portraits, reduce repeated card spacing and use 44×44 px map controls with a 330 px map height. Retain safe-area clearance for the sticky call bar and the existing mobile navigation/booking dialog. No third-party resource loading, map startup, booking iframe source or playback behavior is changed. The two structural video-selector wrappers use display:contents outside mobile so the desktop/tablet layouts are preserved. Mobile-only decorative source micro-labels in testimonial cards are hidden because the source is already explained beside the player.
