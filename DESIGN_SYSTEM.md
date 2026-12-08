# Design system

Family Hearing Practice · Better Hearing Health · Flower Mound, TX

## Visual direction

Use a warm editorial healthcare style with clear service information, generous type, authentic practice proof, and a distinct booking action. The first screen should show the practice identity, hearing evaluation service, Flower Mound, the benefit of reviewing results during the visit, the Google badge, and **Book Appointment**. Review the initial mobile viewport against the live ads once supplied. Follow the [page sequence](PAGE_STRATEGY.md) and [message hierarchy](CONTENT_DIRECTION.md).

## Color and type

| Role | Color | Usage |
|---|---|---|
| Brand blue | `#197FC4` | Brand accents, selected graphic details, and the supplied CTA color where label contrast qualifies. |
| Action blue | `#136DAD` | Solid primary buttons and mobile sticky phone control with white text and icons. White on this blue is about 5.5:1. |
| Dark blue | `#105887` | Hover and active fills. |
| Brand brown | `#4E3110` | Headings and editorial emphasis on light surfaces. |
| Body text | `#2D2925` | Body copy and high-readability labels. |
| Warm white | `#FFFDFC` | Main page surface. |
| Warm tint | `#F7F2EB` | Review section and other quiet moments that benefit from a section boundary. |
| Pale blue | `#EEF6FC` | Expanded answers and supporting surfaces. |
| Border | `#DDD4C9` | Quiet dividers and noninteractive boundaries. Use a darker outline for fields and controls when needed for contrast. |

The medium blue is from the brief. The darker action blue is the approved accessibility adjustment. Brown on the brief’s blue is about 2.75:1, and white on that blue is about 4.31:1. Use the darker blue with white for regular-sized CTA labels. Pair links with visible underlines outside button treatments. Give all controls a visible keyboard focus indicator that stands out from the button and surface.

- Use **Outfit** for headings, typically at weight 600–700. Use a responsive H1 of about 36–56 px with 1.06–1.15 line height. H2s run about 28–40 px. Use 21–26 px for H3s and component titles.
- Use **Montserrat** for body copy, typically at weight 400–500 and 16–18 px with 1.55–1.7 line height. Keep critical trust details and form instructions at readable sizes. Use a system sans-serif fallback for each font.
- Set **controls** in Montserrat 600, typically at 16 px. Keep labels short and plainly worded.

## Layout and responsive behavior

- **Grid and width.** Center content within a 1,200 px maximum width. Use 24–40 px horizontal gutters on tablet and desktop and 20 px on mobile. Desktop uses a 12-column grid, tablet can use 8 columns, and mobile can use 4 columns or a single content column. Limit body text to roughly 65 characters per line. Give the FAQ and form a readable width of about 680–740 px.
- **Breakpoints.** Use under 640 px for the mobile layout, 640–1023 px for tablet, and 1024 px and above for desktop. At intermediate widths, stack the hero or simplify the header before the logo, navigation, and CTAs begin to crowd. Check both around the booking embed’s 600 px height breakpoint and on narrow viewports.
- **Spacing and surfaces.** Use an 8 px rhythm for layout, with 16–32 px between related blocks and about 44–64 px between major sections on mobile, rising to 64–96 px on desktop. Keep cards and image frames around 12–16 px radius and buttons around 8–10 px. Favor low-contrast dividers and restrained shadows.
- **Accessibility.** Use control targets around 44 px or larger, semantic headings, shareable anchored sections, and contrast suited to text and controls. Add anchor offset for the sticky header. Use descriptive alternative text for meaningful images and empty alt text for decorative images. Keep motion to brief focus, hover, or dialog transitions and respect reduced-motion preferences.

## Components

| Component | Design and behavior |
|---|---|
| Sticky header | Use the brief’s logo at left, linked to the practice website. Reserve enough space for the supplied stacked asset. On desktop, center a short set of anchors between the logo and the CTA group. Style the confirmed contact number as secondary and **Book Appointment** as primary. Mobile keeps the logo and booking CTA visible and omits the full desktop navigation. |
| Primary and secondary actions | Give **Book Appointment** the solid action color. Use outlined buttons or underlined links for supporting actions. Launch the same booking widget from each primary button. Use a phone icon on the sticky CTA and a location icon before **Get Directions**. Keep icons paired with visible text and hide decorative icons from assistive technology. |
| Hero Google badge | Use a compact, legible Google rating and count near the primary action. Maintain the clinic-specific details from the review source and use text alongside the stars. Keep the badge and CTA in the mobile content stack before the image. |
| Visit steps and support callouts | Use one compact three-step visit sequence. Make same-visit results easy to see. Give existing-device help a modest tinted callout. Use this treatment sparingly so the review section keeps its own visual identity. |
| Reviews | Show the numeric rating, count, selected quotes, and expandable full review text. Prefer a static grid on desktop with up to six, and a vertical layout on mobile with up to three. Lead with the same priority reviews at each size. Let text wrap naturally and retain meaningful excerpts and attribution. |
| FAQ | Use a narrow accordion with real buttons and accessible expanded states, or native disclosure controls. Use dividers and a simple chevron. Keep the hit area generous and the answer text comfortably readable. |
| Booking widget | Use the supplied MyHearingPortal iframe in an accessible modal. Make the modal easy to dismiss with a labeled close control and Escape. Move focus into the open dialog and restore it to the trigger on close. Keep the close control visible while the embed scrolls, and prevent overflow or inaccessible nested scrolling on short screens. Verify the actual widget at desktop and mobile heights before launch. Provide a visible contact fallback after the clinic confirms the contact route. |
| Inline request form | Place the supplied OnspirePulse embed below a clear heading and a short explanation of follow-up. Give the embed a responsive container and useful iframe title. Verify resizing, focus, and submission behavior using approved test data. Keep the provided embed intact unless testing establishes a necessary correction. If the documented autoscroll issue reproduces, verify the compatible identifier change with the embed’s behavior. Load the embed script once. |
| Location and map | Show the street address and hours in text, then the user-supplied OAP map, with **Get Directions** below the address. Preserve the supplied Flower Mound coordinates, map label and external directions destination. |
| Mobile sticky phone action | Use the darker action blue and white label/icon. Set **Call or Text [confirmed number]** per the brief, with a phone link for the required tap-to-call behavior. Where texting is offered, provide an explicit SMS link using the verified number so visitors can choose it. Account for safe-area insets and reserve equivalent bottom space. Keep it out of the booking dialog’s way. |
| Footer | Include Privacy Policy, Visit Our Website, confirmed contact details, and the brief’s copyright. Verify the location-name placeholder resolves to Family Hearing Practice where the deployment platform supports it. |

## Imagery

- For the **hero**, use the group image explicitly selected by the user on December 4, 2026. Show the entire 1402 × 1122 frame on desktop and mobile so all four people and the practice sign remain visible. Use the hosted URL recorded in IMAGE_PROMPTS.md.
- Give **hearing aid care** a single image if it illustrates fit, use, or adjustment. Keep the image secondary to the explanation and make sure any pictured equipment accurately represents what the copy discusses.
- Show the user-approved clinic-site **founder headshot** at its natural 933:1200 aspect ratio, preserving the full portrait. Use a maximum width of 300 px on desktop and 240 px on stacked layouts.
- For the **location section**, use confirmed Flower Mound clinic or Google Business Profile photography if supplied and authorized, particularly if it helps identify the entrance. The map is sufficient while those images are pending.
- Reserve **illustrative AI imagery** for a generic lifestyle concept, such as conversation at home, if the concept adds something the available photography cannot. Review for visual and clinical plausibility. Use real assets for anyone presented as a provider or patient and for any depiction of the actual clinic. The research flagged the existing group image as likely AI-generated, so use the known authentic headshot for practice proof.

## Visual storytelling system

| Scroll moment | Image role and rhythm | What the visitor should take away |
|---|---|---|
| Hero | The first and largest image introduces the practice visually. Keep the copy and booking action in a clean column. | I can book a hearing evaluation in Flower Mound and discuss the results during my visit. |
| Recognition and visit walkthrough | Set both sections mostly in type. Move from familiar listening experiences into a clear, compact process. Let the post-process CTA stand out. | This fits what I’m noticing, and I understand what the appointment involves. |
| Hearing aid support | Use a short editorial block and a callout for existing devices. Add a photo only if it explains the support. | I can ask about options or get help with aids I already own. |
| Founder and reviews | Move from the portrait-led warm ivory team section to a white, text-led review section. Let testimonials carry their own emphasis without additional stock photos. | I know who leads the practice and can read how patients describe their care. |
| FAQ and location | Make the FAQ the quietest reading section. Follow it with a larger map that adds practical context. | I can resolve common questions and see where I’m going. |
| Booking and request | Use a clear closing color band for booking, followed by a calm form surface. Leave the area free of imagery. | I can book now or ask the practice to follow up. |

On mobile, preserve the same order while shortening crops and using stacked layouts. Keep the strongest CTA moments at the first screen, after the process, and at the close. Check the page by scanning headings and visible controls alone. A visitor should be able to identify the service and city, understand the visit’s value, find local proof, and distinguish booking from requesting follow-up.

## Approved Step 5 Hero pattern

Use a vertically centered split at 900 px and above, with roughly equal columns and a 56 px gap. Below that width, stack message, appointment details, booking, proof, and image. Keep the additional Hero phone action on desktop and hide it below 640 px. Keep the supplied mobile sticky contact route accessible. Use the user-selected group image at its natural 1402:1122 aspect ratio at every width, preserving the full scene. This image choice supersedes the earlier Hero evaluation photograph and its crop guidance.


## Step 5 editorial Hero refinement

The user requested a stronger editorial Hero using a supplied reference on December 5, 2026. The following Hero treatment was approved and locked December 5, 2026.

- Use a deep navy surface, `#142F40`, cream headline text, `#FFF9EF`, white supporting text, `#FFFFFF`, and sand emphasis, `#E9CFA5`.
- Set the welcoming Hero H1 in Cormorant Garamond 600, with “Together” in italic sand. Use roughly 44–72 px on larger screens and 42–60 px on narrow screens, with a tight 1.04 line height and balanced wrapping. Outfit and Montserrat continue to govern the rest of the page.
- Keep service and Flower Mound explicit in a small introductory line above the H1. Use the existing source-backed supporting copy and compact timing line.
- Use the brand action blue for a pill-shaped booking button, with a light blue border. Treat the desktop phone action as a pill-shaped outlined button, with cream text, a white (#FFFFFF) border in default and hover states, and a 54 px minimum height.
- Show Google proof directly on the navy background. Use cream rating text with a large 4.9 and a baseline-aligned /5 at half its size, golden stars in #E3A21A, and white supporting text.
- Preserve the supplied image's natural 1402:1122 ratio with a 24 px radius on larger screens and 16 px on mobile. Keep all four people and the sign visible.
- Stack message, booking/proof, and image on narrow screens. The existing sticky phone action remains accessible. Use a sand focus indicator inside the Hero.


## Step 5 Signs editorial pattern

The user approved the editorial-list direction on December 5, 2026 and subsequently requested a problem-focused headline. The restored numbered Signs section was approved and locked December 5, 2026.

- Use the warm tint #F7F2EB for visual relief after the locked navy Hero.
- Set the section headline in Cormorant Garamond 600, approximately 36–56 px on desktop and 34–44 px on narrow screens. Use brown text and balanced wrapping.
- At 960 px and above, use a 5:7 split with a 72 px gap. The left column contains the headline, brief introduction, and caregiver note. The right column contains four editorial rows followed by family history.
- Number the four points using a semantic ordered list with blue Outfit markers 1–4. Give each row an Outfit heading and Montserrat supporting copy with light dividers. Use spacing and type hierarchy to distinguish ideas. Keep the section text-led.
- On mobile, stack the introduction and caregiver note, four rows, family history, and qualification. Use 20 px row spacing, 20 px row headings, and 15 px descriptions.
- Place the medical qualification beneath both columns with a quiet top divider. Retain the existing section anchor, header, and mobile sticky conversion controls.


## Step 5 Evaluation walkthrough

The user approved this treatment on December 5, 2026. The user reopened the section on December 5, 2026 to request a compact treatment. The user requested further visual polish after the compact revision. The compact, polished Evaluation section was approved and locked December 5, 2026.

- Use 48 px section padding on desktop and 40 px on smaller screens. Set the heading at approximately 32–44 px on desktop and 30–36 px on mobile, with enough width for a single line where space allows.
- Keep a light surface after the warm ivory Signs section. Center a Cormorant Garamond 600 heading and Montserrat introduction within 960 px, with “Step by Step” in italic action blue and typical visit timing in a compact pale-blue pill below.
- Use three open columns at 960 px and above and a single-column ordered sequence below. Give each step a quiet blue-gray top divider and attach its number to the heading in a 36 px navy square with 10 px corners and a white number. Set step headings in navy.
- Use 20 px Outfit step headings and 16 px descriptions, reducing descriptions to 15 px on mobile. Use a 28 px desktop gap before the steps and 24 px on mobile. Keep numbers and headings together in the stacking order.
- Retain the native test-details disclosure under the second step, including a visible keyboard focus state and a 44 px summary target. Its expansion should flow with the document.
- Finish with a compact navy booking panel with cream heading, white copy and phone link, and a blue pill-shaped booking button with a light-blue border. Use 18 px by 22 px desktop padding and 20 px mobile padding. Let the button span the panel width on mobile.
- This pattern applies to Evaluation. Preserve the locked Hero and Signs treatments and all existing booking integration hooks.


## Step 5 Founder profile

The user approved this compact portrait-led direction on December 5, 2026. The founder profile and team cards were approved and locked December 7, 2026.

- Use warm ivory after the light Evaluation section and navy booking panel. At 900 px and above, put a portrait up to 300 px wide on the left and the heading, introduction, and credentials on the right, separated by 64 px.
- Set “Meet Dr. Allison Liberio” in navy Cormorant Garamond 600 at approximately 32–48 px. Place the founder/owner/audiologist role beneath it in action blue.
- Below 900 px, show heading and role first, then a centered portrait up to 240 px wide, followed by profile copy and credentials. Preserve the portrait’s natural aspect ratio.
- Use a single care-focused paragraph and a lightly divided three-point credential list with small check icons. Keep body copy 16 px on desktop and 15 px on mobile, and qualification text at 14 px and 13 px respectively.
- Use 48 px section padding, reduced to 40 px on mobile. Keep team credentials in one supporting paragraph framed across the practice’s locations.


## Additional audiologist cards

The user requested four supporting profile cards on December 7, 2026. The responsive profile-card treatment was approved and locked December 7, 2026.

- Place the cards within the Founder section, beneath a divider and the heading “Meet Our Audiologists.”
- Use four columns at 1100 px and above, two columns from 640–1099 px, and one column below 640 px.
- Give each white card a quiet border, 16 px corners, and a real clinic-site headshot. Desktop portraits are 128 × 160 px, with centered text beneath them.
- On mobile, use an 84 × 105 px portrait beside left-aligned name, role, and short profile. Keep heads visible with a 20% vertical focal position.
- Use navy Outfit names, action-blue roles, and 14 px Montserrat summaries. Include a practice-wide context line and a tracking-number link for Flower Mound provider availability.


## Step 5 Reviews featured-card pattern

The user approved headline option 3, then requested a featured-card composition based on a supplied screenshot on December 7, 2026. The featured-card section was approved and locked December 7, 2026.

- Use a white surface after the locked ivory founder/team section, with 48 px section padding on desktop and 40 px on mobile.
- Set “Patient Stories, in Their Own Words” in navy Cormorant Garamond 600 at approximately 32–48 px. Align the Google summary beside it where space allows and stack it below on smaller screens.
- Display 4.9/5 with a half-sized denominator, golden stars, and 600+ Google reviews. Keep the Flower Mound context visible.
- At 800 px and above, place Peter Taurchini’s featured review in a 1.4fr left column spanning both rows, with Deb Bean and Shannon Primer in a 1fr right column. Stack the three below 800 px. Use 16 px gaps.
- Place the remaining three reviews inside a native “Show 3 more reviews” disclosure, closed initially at every width. Change its label to “Show fewer reviews” while open. Expanded cards use three columns from 800 px and one below.
- Use 18 px rounded corners, quiet borders, and subtle shadows. The large card has a pale-blue gradient, blue top edge, oversized decorative quotation mark, and 23–28 px Outfit text with the results/next-steps fragment emphasized in blue. Smaller cards use white surfaces and 15–16 px text. Put attribution below a divider.
- Native full-review disclosures provide a 44 px summary target, visible focus, and “Read full review” / “Show excerpt” labels. Hide the excerpt while its full text is expanded. Preserve line breaks in the full transcription.
- The user requested removal of the external Google reviews button December 7, 2026. Retain the three-more-reviews disclosure and individual full-review disclosures.

## Step 5 Hearing aid care pattern

The complete section and scrolling desktop support panel were approved and locked December 7, 2026.

- Use warm ivory after white Reviews, with 52 px vertical padding (40 px below 640 px).
- Set the navy Cormorant Garamond 600 title at 36–52 px with blue italic “Built Around You.” Add a small service eyebrow and short conditional introduction.
- At 900 px and above, use 1.6fr/1fr columns separated by 48 px. Stack below 900 px. Use three numbered editorial rows with quiet dividers, navy Outfit headings and 15 px body text.
- Give existing wearers a navy panel with 20 px corners, cream serif heading, white copy, sand icon/eyebrow, and a full-width blue pill booking button. Place the panel after the care list on mobile.
- Native expandable device details retain a 52 px summary target, keyboard behavior, visible focus, and a rotating chevron. Keep the non-cure and variable-benefit note visible below the layout.
- Remove the large image placeholder. Authentic fitting photography may be reconsidered with the user if a suitable source becomes available.

On December 7, 2026, the user requested that the right panel follow scrolling. Group the heading and stages in the left column so the navy panel has a natural scroll range. At desktop widths of 900 px and above and viewport heights above 700 px, use CSS sticky positioning 24 px below the header, bounded by the care layout. Retain normal flow on mobile and shorter desktop viewports so the whole panel stays accessible. No scripted parallax or transform animation is required.

## Step 5 FAQ pattern

The complete FAQ section was approved and locked December 7, 2026. Use a white surface after warm-ivory Hearing Aid Care, with 52 px desktop/40 px mobile section padding. At 960 px and above, set an introductory column beside a single accordion column with a 72 px gap and .85fr/1.4fr proportions. Stack below 960 px. Use navy Cormorant Garamond 600 at 36–50 px and blue italic “Before Your Visit.” Keep body copy 14–15 px with comfortable line spacing, and navy Outfit question labels at 16–17 px. Open answers have a pale-blue surface. Native details controls retain keyboard behavior, visible focus, a 60 px minimum question target, and blue rotating chevrons. Place the remaining six questions inside a native More/Fewer questions disclosure. Open only the first priority answer by default; allow independent question expansion. No new CTA or imagery is required.

## Step 5 Location and OAP map

The complete Location section and final link/icon refinements were approved and locked December 7, 2026. Use warm ivory after white FAQ, with 52 px desktop/40 px mobile padding and a navy Cormorant Garamond 600 heading at 36–50 px. At 960 px and above use 1fr/1.45fr information/map columns with a 32 px gap; stack below. The information panel has a white surface, quiet border, 18 px corners, address/directions first, hours second and tracking phone third. Omit the optional clinic image placeholder.

Use the supplied MapLibre GL v4 CSS/JS, OAP SDK, proxy URL, center [-97.07089744232843, 33.0469509988412], zoom 13, cooperative gestures, red marker, clinic popup, bottom-right navigation and OapMaps.initTracking. The map is 450 px tall on desktop/tablet and 350 px below 640 px, with 18 px corners. Place the supplied white clinic/directions card at top left; stretch it with 8 px insets on mobile. Keep popup text readable and links keyboard accessible. External library failure must leave the address and Directions usable and display a short map-unavailable status. Preserve all existing booking/form integrations.

Location refinement requested December 7, 2026: label the map-card link “Open in Maps” and use a paper-plane icon for the “Get Directions” button beneath the address. Preserve both map destinations and the OAP setup.

## Step 5 Closing booking panel

The closing panel and adjacent form-gap adjustment were approved and locked December 7, 2026. Use a navy #142F40 panel with 24 px corners (20 px mobile) on a white section after ivory Location. Center the cream Cormorant Garamond 600 headline at 36–56 px with light-blue #90CEF3 italic Together, and white 15–16 px supporting text with 1.75 line height. Limit the title to 22ch and support copy to 66ch. Use a solid blue pill booking action and a white-outline pill call action, side by side when space permits and full width on mobile. Keep visible white focus outlines. Use 48 px section top spacing (32 px mobile), compact panel padding, and 40 px before the following request heading (32 px mobile). This spacing adjustment is the only change to the request section at this checkpoint; preserve its content and embed.

## Approved inline request-form removal

The user explicitly approved removing Request an Appointment December 7, 2026. The final flow is Closing booking → Footer, with Book Appointment and Call Us as the conversion routes. Remove the inline iframe, its dedicated embed loader and unused form styles. Preserve the booking modal, tracking number and locked section content. Use 48 px closing-section bottom space on desktop and 32 px on mobile before Footer. This decision supersedes earlier inline-form retention and form-gap guidance.

## Step 5 Footer refinement

The user approved and locked the Footer December 7, 2026. Use deep navy #102735, cream/white copy, the existing white logo, three desktop columns at 768 px and above, and a compact mobile stack. Use 40 px top/24 px bottom padding on desktop and 30 px top/24 px bottom on mobile. Logo height is 68 px desktop and 60 px mobile. Office/site/policy links have at least 44 px hit targets and visible white focus outlines. Separate 12 px copyright text with a quiet top rule. Retain the existing body safe-area clearance for the mobile call bar. Preserve business details, destination URLs, and the supplied copyright token; verify its deployment substitution during final QA.

Footer refinement requested December 7, 2026: add “Personalized hearing care and compassionate support for every age in Flower Mound.” beneath the white logo. Use a compact 13 px supporting line with comfortable spacing and muted light text.

## Practice video section — December 8, 2026

User-authorized new second section; visual approval pending. Use white between the navy Hero and ivory Signs. Navy Cormorant Garamond 600 with blue italic headline emphasis, an eyebrow and short intro establish a relaxed editorial section. At 960 px and above use 1.6fr/1fr player/playlist columns with a 32 px gap. At 640–959 px put a two-column playlist below the featured player; below 640 px use stacked compact horizontal thumbnail buttons. Keep the player 16:9, with 20 px corners (16 px mobile) and a centered high-contrast play button. One active preview has pale-blue fill, a blue edge, and aria-pressed=true. Show selected title and clip number below the player. Do not fetch MP4s until the visitor plays a clip; preload=none and no autoplay. Use native controls, playsinline, publisher captions via local Blob tracks, a plain-text transcript disclosure and an external direct-video fallback. Keyboard selection does not move focus or start playback. All four source clips are reachable through the same player. No additional booking CTA is needed here.

Practice-video refinement requested December 8, 2026: replace the headline with “Your Hearing Questions, Answered” and supporting text with “Hear from our team about hearing changes, what testing involves, and choosing hearing aids.” Remove the hard headline break and restrictive header/copy widths so text flows naturally across available space. Preserve all video controls, sources, transcripts and captions.

Approved order refinement — December 8, 2026: move the practice videos after Evaluation and before Founder/team. The user approved this recommendation to put Signs and the visit explanation ahead of optional video viewing. This supersedes earlier second-section placement instructions. Preserve all existing content, styling, video sources, captions and controls.

## Approved final readability and focus refinements — December 8, 2026

The user approved final-review recommendations 1, 2 and 4, explicitly excluding resource-loading changes. Replace the footer location-name token with literal Family Hearing Practice. Increase small helper/qualification text to 14 px for Hero review proof and timing, video instructions/transcript/direct links, hearing aid qualification, mobile practice facts/team role, review attribution/rating context, hours, footer reassurance/hours/copyright. Add a white 3 px keyboard-focus outline with 5 px offset to the navy hearing-aid panel’s booking button. Preserve existing script behavior, external URLs, iframe source/loading, map initialization timing, typography hierarchy and section order. This supersedes prior instructions to retain the footer token and earlier 12–13 px helper-text specs. Published map/tracking/booking verification is still outstanding.

## Reviews video-led redesign — December 8, 2026

Explicitly requested by the user; visual approval pending. Supersede the earlier large written-quote feature with a large patient-video player. Use white, navy headings, pale-blue selected choices and quiet rules. At 960 px and above use a 1.6fr/1fr player/shortlist split. Below, stack the player above three story choices; use a three-column shortlist at tablet widths 640–959 px and compact horizontal choices on mobile. The initial shortlist contains stories 01–03. Put stories 04–12 under “Explore 9 more patient videos,” with three gallery columns from 800 px and one below. Use authentic source posters and one native player with controls, playsinline, no autoplay and preload=none. Switch source/poster/title/direct fallback on selection without starting playback or moving focus. Automatically pause the other page video when either player starts so audio does not overlap.

Separate the written Google block with a top rule, 30 px spacing, a navy Outfit heading and its own Google rating summary. Use three equal written review columns from 800 px and one below. Preserve the existing full-quote disclosures and the three-more-written-reviews disclosure. Remove superseded featured-card styling. All six full written quotes remain exact. Keep 14 px help/qualification text and keyboard-operable buttons/disclosures. No source captions are available for the testimonial clips; the practice-video caption controls are unchanged.

## Header navigation refinement — December 8, 2026

The user explicitly requested improving the header and making all navigation links proper. Provide eight links in page order: Signs → #signs; Your Visit → #evaluation; Videos → #practice-videos; Our Team → #about; Reviews → #reviews; Hearing Aid Care → #hearing-aids; FAQs → #faq; Location → #location. Retain the supplied practice logo/home URL, campaign phone and existing booking-modal trigger. At 1100 px and above, use a separate navigation row beneath the logo/contact row. Below 1100 px, use a keyboard-operable disclosure menu with aria-expanded/aria-controls; close on section selection, Escape, outside click and desktop breakpoint change. Escape returns focus to the menu button. Use a two-column dropdown on smaller screens, with bounded internal scrolling for short viewports. Show a subtle current-section state via aria-current=location. Keep all links at least 44 px high and preserve the mobile call bar. Update the shared header-height offset so anchors and sticky content remain clear of the new header. All page sections, video collections, map initialization/loading and booking settings remain unchanged. The header awaits visual approval.

## Simplified single-row header — December 8, 2026

The user requested only four or five links and required navigation in the same line as the logo and CTAs. Supersede the eight-link/two-row desktop design with five links: Your Visit (#evaluation), Our Team (#about), Reviews (#reviews), FAQs (#faq), and Location (#location). Keep the logo, centered navigation, tracking-phone link and booking button in a single 84 px desktop row. Retain the accessible five-link menu below 1100 px, with tablet/mobile heights and existing menu/active-link behavior. All sections remain in the page; only header navigation is simplified. Preserve the booking widget and external-resource loading behavior.

Header spacing refinement requested December 8, 2026: increase the desktop navigation gap from 2 px to 16 px, retaining the five-link single-row header and the existing mobile/tablet menu spacing.

## Approved seven-video testimonial selection — December 8, 2026

The user explicitly selected current patient testimonials 5, 6, 7, 8, 9 and 10 plus Review roundup, removing all other clips and renumbering. Map old story 05→new01, 06→02, 07→03, 08→04, 09→05 and 10→06. Keep Review roundup seventh with its descriptive label. Feature new story01, show choices01–03 initially, and put04–06 plus roundup under Explore 4 more videos. Update the player position counter to seven total and remove excluded URLs/posters from the data and markup. Preserve Google written reviews, practice-video collection, all other sections, navigation, and booking/map integrations. This exact selection supersedes all previous testimonial-count/order instructions.

Reviews heading refinement requested December 8, 2026: stack the main headline above the supporting sentence, both left-aligned. Remove restrictive headline/subheadline width limits and the former side-by-side flex layout. Preserve all testimonial videos, written reviews and controls.

Video-link removal requested December 8, 2026: remove the visible external Open this video links beneath both practice and patient players, their unused CSS and source-switching references. Update playback-error copy to suggest retrying or choosing another video rather than referencing a removed link. Preserve native player controls, captions/transcripts where available, all video sources and the unsupported-browser fallback inside each video element. This supersedes prior requirements for visible external video fallback links.

Practice-video transcript removal requested December 8, 2026: remove the Read video transcript disclosure, unused transcript styles/data and switching references. Change helper copy to say English captions are available. Preserve all four caption tracks, video sources, controls, and the patient testimonial collection. This supersedes earlier visible-transcript requirements.

## Mobile optimization — December 8, 2026

The user authorized mobile optimization of the full page. Preserve section order, all source text/media, the six selected patient stories plus roundup, and desktop presentation. Under 640 px: use a 36–48 px naturally wrapping Hero title; tighten Hero/section spacing; retain readable 14–16 px body/helper text; turn the four practice-topic choices and the three initial testimonial choices into native horizontal swipe rows with visible overflow cues and scrollbars. All selectors remain keyboard-operable, and focused choices scroll into view. Keep the additional patient-video disclosure, full written reviews, FAQ and hearing-aid detail disclosures available. Compact provider cards to 72×90 px portraits, reduce repeated card spacing and use 44×44 px map controls with a 330 px map height. Retain safe-area clearance for the sticky call bar and the existing mobile navigation/booking dialog. No third-party resource loading, map startup, booking iframe source or playback behavior is changed. The two structural video-selector wrappers use display:contents outside mobile so the desktop/tablet layouts are preserved. Mobile-only decorative source micro-labels in testimonial cards are hidden because the source is already explained beside the player.

FAQ headline refinement requested December 8, 2026: remove the explicit line break in “A Few Answers Before Your Visit,” preserving italic emphasis and allowing natural wrapping.

## Replace mobile sideways video navigation — December 8, 2026

The user rejected the horizontal sliders because visitors may not discover sideways swiping. On phones, replace the practice rail with four full-width numbered topic rows; hide the repetitive practice thumbnails visually and use the existing clip numbers as circular markers. Replace the initial patient-video rail with three stacked full-width thumbnail cards. Keep the remaining four patient videos under the existing Explore 4 more videos disclosure. Remove swipe instructions and the mobile-only horizontal-focus scrolling script. All choices are discoverable through normal vertical reading; preserve keyboard/touch selection, featured players, sources, no-autoplay behavior and desktop/tablet presentation. This supersedes the earlier mobile swipe-row design.

Map-height refinement requested December 8, 2026: increase the OAP map to 540 px on desktop/tablet and 440 px below 640 px. Consolidate the mobile height override; preserve all map controls, data and tracking.

Testimonial-list refinement requested December 8, 2026: place Explore 4 more videos beneath the three initial choices inside the right-hand testimonial column. Expand the remaining four choices as a vertical thumbnail list in that column, rather than a separate gallery below the featured player. On tablet the disclosure spans the choice grid; on phones it follows the three stacked choices. Retain all seven videos, native keyboard disclosure, source switching, written reviews and other sections.

Hero testimonial shortcut requested December 8, 2026: add “Watch Patient Testimonials” below the existing booking/call CTAs and above the Google proof. Use a secondary cream-outline pill with a play icon, full width on phones. Anchor it to #patient-testimonials at the patient-video layout, with sticky-header scroll clearance. Preserve booking/call priority and all playback behavior; this shortcut navigates without autoplay.

Patient Stories link refinement requested December 8, 2026: replace the Hero outlined button with an underlined “Watch Patient Stories” text link, retaining its play icon, 44 px touch target, and #patient-testimonials destination. Rename the existing Reviews navigation item to Patient Stories, preserving the #reviews destination and five-link single-row header. This supersedes the prior Hero shortcut button styling and testimonials wording.

Hero timing emphasis requested December 8, 2026: set “Painless testing · Typically 30–60 minutes” to font-weight 700 across viewport sizes.
