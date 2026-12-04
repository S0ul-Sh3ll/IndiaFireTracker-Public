<div align="center">

<img src="docs/icon.png" width="120" alt="India Fire Tracker icon">

# India Fire Tracker

### Fires across India, seen from space

See where fires are burning across India from NASA satellite data, where their smoke may drift, and what the air is like where you live. No account, and your place stays on your phone.

![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3ddc84?logo=android&logoColor=white)
![No account](https://img.shields.io/badge/account-none-2f6bff)
![Data](https://img.shields.io/badge/data-NASA_%C2%B7_MET_Norway_%C2%B7_CPCB-e8590c)
![Price](https://img.shields.io/badge/price-free-22834a)
![Made with Jetpack Compose](https://img.shields.io/badge/made_with-Jetpack_Compose-4285f4?logo=jetpackcompose&logoColor=white)

<img src="docs/screenshots/fires.png" width="31%" alt="Fire spots across India on a NASA satellite photo">&nbsp;
<img src="docs/screenshots/haze.png" width="31%" alt="Smoke, dust and smog map">&nbsp;
<img src="docs/screenshots/smoke.png" width="31%" alt="Smoke forecast animation with wind arrows">

<img src="docs/screenshots/air.png" width="31%" alt="Air quality with health advice">&nbsp;
<img src="docs/screenshots/weather.png" width="31%" alt="Seven-day weather">&nbsp;
<img src="docs/screenshots/week.png" width="31%" alt="Fires and air quality over the last 7 days">

</div>

---

## What it does

**Fires across India**
- Fire spots from the last 24 hours, from NASA FIRMS (VIIRS on NOAA-20 and NOAA-21)
- A real NASA satellite photo under the map; zoom as close as about 3 km across
- Tap a fire spot for when and which satellite saw it, how strong it was, and open it in Google Maps
- Counts by state and district, the last 7 days, and the same days last year

**Smoke, dust and smog**
- NASA's reading of what is in the air, so you can tell cloud from smoke
- An animation of smoke drifting with the wind over the next 36 hours, with arrows and arrival times

**Air quality and weather for your place**
- CPCB station readings where there is a station nearby, and NASA's air-quality model
- The last 7 days of air quality and the next 7 days of weather
- Any city, any of 734 districts, or a pin on the map

**Morning summary, widget and share card**

**Good to know:** satellites see heat, not the cause. Smoke paths and model AQI are estimates, not an official advisory or medical advice.

## Privacy

Read the [privacy policy](PRIVACY.md). In short: no account and no location permission. The app downloads public data for the places you pick and shows a Google AdMob banner.

## Data sources

Fire data: NASA FIRMS. Satellite photo and aerosol map: NASA GIBS / Worldview. Air-quality model: NASA GEOS-FP (GMAO). Station AQI: CPCB via data.gov.in (Government Open Data License - India). Wind and weather: MET Norway (CC BY 4.0).

India Fire Tracker is an independent app, not affiliated with or endorsed by NASA, NOAA, CPCB, the Government of India or MET Norway.

## Support

Questions, bugs or ideas: rishabhdahiya.work@gmail.com, or [open an issue](https://github.com/S0ul-Sh3ll/IndiaFireTracker-Public/issues).
