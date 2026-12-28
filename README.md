# NUR · Islami në shqip

NUR brings Quran reading, recitation and daily prayer times together for Albanian speakers. Tap a verse to see its Albanian translation, replay the audio or save it for later. The page stays open while you listen.

![Dark tablet design with Al-Baqarah 2:2 highlighted on the left and its Albanian translation below the right page](reader.jpg)

*Tablet design preview · The selected verse and its translation stay visible together.*

## My role

**Ornelt Lemellari** · Product and development

I defined the reading experience, chose which features to prioritize and reviewed changes against everyday situations, from losing a connection to reopening the app after an update. I used AI coding tools to help implement features, write tests and investigate bugs.

## Three engineering decisions

### Which verse should open?

A reader stops at verse 2:10. Later, they open 2:152 from the daily verse and immediately switch to the page view. If the saved position finishes loading last, it can take them back to 2:10. NUR gives the reader’s explicit selection priority and uses the saved position when they return without choosing a verse.

### When should listening progress advance?

A recording can fail to load after a reader taps play. NUR tracks loading and playback separately so that an unavailable recording does not count as a verse the reader has heard.

### How do you test a transparent widget?

A faint border can disappear against a dark wallpaper. To check the Android prayer widget, the test compared screenshots of the same wallpaper with and without the widget, checking pixels along the edges as well as inside the transparent areas.

## Technology

| Area | Tools |
| --- | --- |
| Mobile interface and shared logic | React Native, Expo, TypeScript |
| Platform integrations | Kotlin for Android, Swift for iOS |
| Backend | Supabase, PostgreSQL |

## Testing

Android emulator checks included interrupted downloads, offline playback and restoring reading progress after an update. Browser checks covered light and dark themes and enlarged text. Native iOS testing is still pending.

---

This repository contains a project overview and a design preview. The application source code, build files and internal tools are private.
