<table>
<tr>
<td width="50%" align="center">
<img src="milestones-icon.png" alt="Milestones App Icon" width="300">
</td>
<td width="50%" valign="top">

## Milestones

**Because your life isn't one moment — it's all of them.**

A seven-sense journal for iOS. Capture moments through sight, hearing, touch, smell, taste, balance, and body awareness — timestamped, geotagged, and weather-tagged automatically.

Every entry filed as `YYYY MMM DD HHMM Title` — the timestamp is the arbiter of truth.

**Status:** In Development

</td>
</tr>
</table>

---

## Key Features

### The Journal
- Every entry timestamped, geotagged, and weather-tagged automatically
- Write about the past, present, or future — any date you choose
- Attach photos from camera, album, or the web via share sheet
- Seven sense prompts: sight, hearing, touch, smell, taste, vestibular, proprioception

### The Index
- Your life's significant dates — a living timeline in the back of the journal
- Add milestones anytime: birthdays, graduations, moves, losses, firsts
- Tap any milestone to see real historical weather for that date and location
- Promote any journal entry to a milestone

### The Time Machine
- Navigate your entire life on a visual timeline
- Milestones appear as bookmarks with custom icons
- Historical weather via WeatherKit (data back to the 1970s)
- Dial/slider interface to spin through time

### Auto-Capture
- **WeatherKit** — temperature, humidity, sky conditions, wind, UV on every entry
- **CoreLocation** — geotagged and timestamped
- **HealthKit** — steps, heart rate, activity (Apple Watch)
- **ShazamKit** — identify songs playing around you, save to your journal

### Share Sheet
- Capture from Safari, Photos, or any app
- News articles, obituaries, old photos, documents
- PDF files with inline previews
- EXIF date and location extracted automatically

---

## The Seven Senses

| Sense | Input Method |
|-------|-------------|
| **Sight** | Camera, photo album, share sheet images |
| **Hearing** | ShazamKit song ID, ambient sound level |
| **Touch** | Describe texture/sensation, auto-log temperature |
| **Smell** | Describe the scent, attach a photo |
| **Taste** | Photo of food/drink, describe the flavor |
| **Vestibular** | Auto-log movement, steps, GPS route |
| **Proprioception** | Auto-log workout, heart rate, body state |

---

## Roadmap

| Version | Name | Focus |
|---------|------|-------|
| v1.0 | The Journal | Core entries, weather, location, the index, four senses (sight, smell, taste, touch) |
| v1.1 | Sound & Senses | ShazamKit, HealthKit, hearing, vestibular, proprioception |
| v1.2 | Share Sheet & Content | Share extension, PDFs, news clippings, EXIF extraction |
| v1.3 | The Time Machine | Visual life timeline, milestone bookmarks, dial UI |
| v1.4 | Life Integration | iCal, anniversary auto-entries, food/calorie logging, GPS routes, JournalKit |

---

## Tech Stack

- **SwiftUI** + **SwiftData** + **CloudKit**
- **WeatherKit** — current + historical weather
- **ShazamKit** — song identification
- **MusicKit** — playback
- **HealthKit** — biometric + activity data
- **CoreLocation** — geotag
- **CoreMotion** — movement + orientation
- **PhotosUI** — camera roll access
- **EventKit** — calendar integration
- **QuickLook** — PDF previews

---

*Engineered with Claude by Anthropic.*

*License: GPL v3 — Share and share alike with attribution required.*
