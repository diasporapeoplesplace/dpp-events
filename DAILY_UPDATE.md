# Daily calendar update: how to run it

This is the routine for keeping diasporapeoplesplace.org/events current. The site reads `events.json` and the images in `flyers/`. A push to `main` deploys through GitHub Pages; check it with `gh run list -L 1`.

## 1. New flyers from Google Drive

The flyer folders live in the shared Drive folder "Community Events" (id `1ETNtpW7r0Rg-A7WPqkDxo-U-7IsTGjkf`):

- November Events: `1Gd7JHcFpjxMbeWyxM3ifIpc9dNbFtkwp`
- December Events: `1BFjcgUoxf-1SUmEcssABx93fQ69rz5Vk`
- General/Recurring Events: `1YcrNmuv-8z-KUYENeaWofGAidHtXZtvj`
- DPP Events Inbox (flyers for the calendar): `18ROclbAO83wC8vwx9wAtxJvATzttz35P`
- IG post (`1qRM-ChZLkb1GmTkfcPC_EBgMNwlBUDGQ`): flyers picked for that week's Instagram carousel, mixed with DPP's own slides. Add only event flyers that aren't on the site yet.
- Any newer month folder (January Events, etc.) inside Community Events

Search those folders for images created in the last 2 days, plus anything not yet on the site. Download each one with the Drive connector, look at it, and take every detail from the flyer itself.

Skip any event that is already in `events.json` (same date and same event, even if the name is worded differently). Skip working docs and DPP's own carousel slides (cover, mid and end slides).

## 2. Our own sourcing

Spend a few searches looking for new public events in Greater LA from organizers already on the calendar (the `host` values in `events.json`) and from similar groups. Look at their websites, Eventbrite, Partiful, Luma and venue calendars. Instagram usually blocks automated reading.

Then do a host-by-host sweep (added Nov 27, 2026). Go through the past hosts and venues in `events.json` (the `host`, `instagram` and `venue` values), including at least: Midnight Books, Radical Hood Library, Holy Ground / Watermelon Books, La Librería, Self Help Graphics & Art, Las Fotos Project, LibroMobile, Scribble Community (its MATO venue page), Lopez Urban Farm, Da Poetry Lounge, PYM LA-OC-IE, Folk for Falastin, Latino & Muslim Unity, South Asian Network, CASA SGV / Peoples' Café / Memories of El Monte, Arab Cinema Club, Watermelon Pictures, Flavors From Afar / Tiyya, Kiefy Studio / Rawy Films, Sacred Path, Mazikaa Enterprise (San Diego; only their big events such as Our Neighborhood / حارة, per the Beyond Greater LA rule; IG @mazikaaenterprise, site mazikaa-enterprise.square.site; listings also appear on San Diego Made Factory's events page and ma.to), and any host added since. For each, open their website events page and look for them on Eventbrite, Luma, Partiful, Posh and MATO (ma.to). Try Instagram once per run, and if it's blocked, say in the report which hosts post only on IG. Running this sweep through two parallel subagents works well.

When an event has no flyer, only a listing with a photo, use that photo as the image (added Dec 3, 2026, per Soha). Crop a photo to 4:5 so it fills the card; never crop a real flyer that way.

Venue default photos (added Dec 3, 2026, per Soha): when an event at one of these venues has no flyer or photo of its own, copy the venue's default image to the event's flyer file name instead of making a name card.
- Blackbird Books & Coffee (Huntington Beach): `flyers/default_blackbird-books-coffee.jpg`
- Lopez Urban Farm (Pomona): `flyers/default_lopez-urban-farm.jpg` (Soha chose this banner on purpose; use it as is)

When neither a flyer nor a photo can be downloaded (the proxy often blocks MATO, Squarespace, Wix and Eventbrite image hosts), make a DPP name card in the same style as `flyers/template_name-card.jpg`. Only put details on the card that the page states, and never write "FREE" unless the page says so. In the report, list every new name card with its event link so Soha can grab the flyer or photo.

Only add an event you actually saw on a page you opened. Never guess a date.

## 3. Sourcing rules (the founder's)

- Beyond Greater LA (added Dec 12, 2026, per Soha): only big events outside Greater LA (San Diego, the Bay Area and elsewhere in California) belong here: concerts, conventions, summits, festivals and fairs. Keep skipping smaller events outside Greater LA (workshops, trainings, meetups, readings, small markets). Big national events elsewhere in the US also qualify (added Jan 1, 2027, per Soha, starting with the Palestine Policy Conference in Washington, DC). List the big ones with `"region": "beyond"` and an `area` such as "San Diego", "Bay Area" or "Washington, DC". They show in their own "Beyond Greater LA" section at the bottom of the events page and stay off the homepage strip. All other rules still apply. Don't spotlight them or add their hosts to the TPM pitch list.

- An event belongs when it relates to creativity, advocacy or liberation in Greater LA, across a wide range of BIPOC and diaspora communities. The calendar should not become a Muslim or Arab echo chamber.
- Exclude anything that promotes Zionism or its allies. Screen hosts, sponsors, venues and co-presenters.
- Exclude Wahhabism and Saudi-backed initiatives.
- Exclude events centered on alcohol. Community, creative or film meetups that happen to be held at a bar (for example a SWANA filmmakers meetup) are fine to list; describe them without the drinking.
- Exclude events where queerness is the main focus.
- Exclude any event whose flyer or promo shows nudity (added Nov 20, 2026).
- Creativity alone isn't enough: an event needs a clear tie to liberation or entrepreneurship (for example a fundraiser for Palestine, or a makers market). Junior High LA's arts events were dropped for this; revisit if they host a fundraiser (added Nov 20, 2026).
- Exception for music (added Dec 15, 2026, per Soha): include SWANA-related musical events (concerts, festivals, listening nights) even when the tie to liberation or entrepreneurship is thin. All the exclusions above still apply.

## 4. Listing format

- Match the existing schema: `name`, `date` (YYYY-MM-DD), `until` (optional), `start`, `end`, `venue`, `area`, `community`, `type`, `price`, `desc`, `host`, `instagram` (no @), `link`, `flyer`, plus optional `recurring` (a label such as "Every Saturday" or "Ongoing" for weekly, series or open-ended listings; leave it off for one-time events) and `spotlight` (true only for bigger social justice events; keep 3 to 5 upcoming spotlights, replacing ones that have passed). Events hosted by For Your Viewing Pleasure (FYVP) are always spotlighted (added Dec 3, 2026, per Soha). Reuse the existing vocabulary for area, community and type.
- Always go with what the flyer says. If there's no location, set venue to "Contact organizer for location". Keep every eligible event.
- Write `desc` as 1 or 2 warm, plain sentences. No em dashes. Never use "we don't X, we Y" phrasing, and never use the words "queer" or "gay".
- Flyer file names start with the event date: `YYYY-MM-DD_short-slug.jpg`. Save as JPG, max 1600px on the long side, quality around 88.

## 5. Clean every flyer image

- Crop away black or white padding bars.
- Crop away screenshot elements: phone status bars, Instagram profile icons and avatars, carousel arrows and dots, like and comment bars, captions and app chrome.
- Look at the result before saving, and keep the whole flyer.
- Re-check all upcoming flyers already in `flyers/` too, and fix any that still show these elements.

## 6. TPM pitch list (added Dec 3, 2026, per Soha)

Every run that adds events also updates the Google Sheet "TPM Pitch List" (id `1Oe-Pg4ZMyNtL_bh5eKAy6JyD6L1gaE5P4V6_wygVIBE`, tab `Pitch List`). It lists hosts Soha can pitch on bringing The Peoples Marketplace (TPM) or a few vendors to their event.

- For each new event, check if its host belongs on the list. Add hosts that produce screenings, concerts, comedy, poetry nights, fundraisers, festivals, walks, runs or community gatherings, where vendors would add to the event.
- Leave off hosts that already run their own markets (bazaars, craft fairs, night markets), Zoom or online events, and anything that conflicts with DPP's non-negotiables (alcohol-centered, Zionist ties, Wahhabi or Saudi-backed, events where queerness is the main focus).
- First read column A (`Pitch List!A:A`). If the host already has a row, leave it alone. Never edit or reorder existing rows, and never touch columns C and D (Reached out, Yes / No), which Soha fills in.
- Append new hosts with `append_values` on `Pitch List!A1`, four columns:
  - Name: `Host: Event (Mon D)`
  - Contact info: IG handle plus a website, ticket link or email from the flyer or page
  - The last two columns blank
- In the report, list the hosts added to the pitch list.

## 7. Ship it

- Confirm `events.json` loads as valid JSON.
- Commit with a short message.
- Push to `main` and confirm the deploy started.
- Report what was added, skipped and cropped, and anything unclear on a flyer.
