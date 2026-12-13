# تقويم أم القرى — Umm Al-Qura Calendar

Hijri and Gregorian calendar app for Android. Hijri dates follow the **Umm Al-Qura calendar**, the official calendar of Saudi Arabia.

By **Saleh Khaled Saleh Alzhrani** — [github.com/1324Sa](https://github.com/1324Sa)

## Features
- Monthly calendar in **Hijri** or **Gregorian** view, each day showing both dates
- Today's date in both calendars
- Date converter: Gregorian → Hijri and Hijri → Gregorian (1356–1500 AH)
- **Payment dates**, each with its own color, section and filter:
  - Government salaries — 27th of each Gregorian month (Ministry of Finance)
  - Citizen's Account — 10th of each Gregorian month (Citizen's Account program)
  - Developed Social Security — 1st of each Gregorian month (Ministry of Human Resources)
  - Friday → Thursday before, Saturday → Sunday after; official Eid exceptions included
- Upcoming occasions with countdown: Ramadan, Eid al-Fitr, Day of Arafah, Eid al-Adha, Islamic New Year, Ashura, Founding Day, Flag Day, National Day
- Arabic / English, week starts on Sunday, Friday highlighted
- Works fully offline, blue and gray design

## How the Hijri dates are computed
The app uses the Umm Al-Qura tables built into the system's ICU library (`islamic-umalqura` calendar), so no internet is needed. Every day from 1356 to 1500 AH was checked to convert both ways correctly.

## Build the APK (GitHub Actions)
1. Create a new GitHub repo (for example `umm-alqura-calendar`) and upload all these files to the `main` branch, including the `.github` folder.
2. GitHub Actions builds the APK automatically (about 5 minutes) — see the **Actions** tab.
3. Download `Umm-AlQura-Calendar.apk` from the repo's **Releases** page (or from the Actions run's artifacts) on your phone and install it.

## Project layout
```
www/index.html                  the whole app (HTML/CSS/JS)
icons/                          launcher icons
capacitor.config.json           Android app settings (app id, name)
.github/workflows/build-apk.yml APK build
```
