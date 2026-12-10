# US Time Zone Converter

A real-time tool for converting between US time zones with automatic daylight saving time detection.

## 功能 / Features

- 🕐 **Real-time Display** — Displays current time in all US time zones
- 🌍 **US Time Zones Supported** — EST/EDT, CST/CDT, MST/MDT, PST/PDT, AKST/AKDT, HST
- ⏰ **DST Detection** — Automatically detects and adjusts for daylight saving time
- 🇹🇼 **Taipei Reference** — Shows Taiwan time (UTC+8) for coordination with US partners
- 📱 **Responsive Design** — Works seamlessly on desktop and mobile devices

## 使用方法 / Usage

1. Open `us_time_converter.html` in a web browser
2. View current times across all US time zones
3. Use the time input to convert specific times
4. Select the source time zone for conversion

## US Time Zones

| Time Zone | Abbreviation | UTC Offset (Standard) | UTC Offset (DST) |
|-----------|--------------|----------------------|------------------|
| Eastern | EST/EDT | UTC-5 | UTC-4 |
| Central | CST/CDT | UTC-6 | UTC-5 |
| Mountain | MST/MDT | UTC-7 | UTC-6 |
| Pacific | PST/PDT | UTC-8 | UTC-7 |
| Alaska | AKST/AKDT | UTC-9 | UTC-8 |
| Hawaii | HST | UTC-10 | UTC-10 |

## 技術細節 / Technical Details

- **Framework**: Vanilla JavaScript (no dependencies)
- **Browser Support**: All modern browsers (Chrome, Firefox, Safari, Edge)
- **Automatic Updates**: Time updates every minute

## Daylight Saving Time

US DST schedule:
- **Start**: 2nd Sunday in March at 2:00 AM
- **End**: 1st Sunday in November at 2:00 AM

The converter automatically applies DST rules based on the current date.

## 連結 / Links

- 📄 HTML File: `us_time_converter.html`
- 🌐 Live Version: https://cowkuo.github.io/Tool/clock/us_time_converter.html

---

**Purpose**: Helping engineers and partners coordinate meetings across US and Taiwan time zones.

**Last Updated**: 2026-12-10
