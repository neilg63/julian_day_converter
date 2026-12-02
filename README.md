[![mirror](https://img.shields.io/badge/mirror-github-blue)](https://github.com/neilg63/julian_day_converter)
[![crates.io](https://img.shields.io/crates/v/julian_day_converter.svg)](https://crates.io/crates/julian_day_converter)
[![docs.rs](https://docs.rs/julian_day_converter/badge.svg)](https://docs.rs/julian_day_converter)

# Julian Date Compatibility Methods for Chrono

This library provides compatibility with astronomical applications that use Julian Dates as 64-bit floats. A *Julian Date* (JD) is the Julian Day Number plus the fraction of a day elapsed since the preceding noon UT, referenced from the start of the Julian period at 12 noon on 24th November, 4713 BCE (-4713-11-24T12:00:00 UTC). Julian Dates facilitate calculations over extended periods and should not be confused with the Julian Calendar, which affects leap year rules.

This crate adds three traits to supplement Rust's standard datetime crate, Chrono, as well as four standalone functions to convert directly to and from Unix timestamps. All date-time values are in UTC but can be converted to a timezone-aware *chrono::DateTime*.

Please note that Julian Day values as 64-bit floats are always rounded to the nearest millisecond with *chrono::NaiveDateTime*. Prior to version 0.4.3, they were rounded to the nearest second. 

## Direct Functions

- `unixtime_to_julian_day(ts: i64) -> f64`
- `unix_millis_to_julian_day(ts: i64) -> f64`

These functions convert Unix timestamps directly to Julian days as 64-bit floats, compatible with many astronomical applications. The first converts Unix timestamps as seconds, and the latter as milliseconds.

- `julian_day_to_unixtime(jd: f64) -> i64`
- `julian_day_to_unix_millis(jd: f64) -> i64`

These functions convert a Julian Day to a signed 64-bit integer that represents the time elapsed either in seconds or milliseconds since the start of 1970 UTC.

If the second timestamp has to be cast to a 32-bit integer, dates before 1902 and after 2038 will be out of range. With 64-bit integers, the range is approximately ±292 million years with milliseconds and ±292 billion years with seconds. 

- `julian_day_to_weekday_index(jd: f64, offset_secs: i32) -> u8`

Calculates the weekday index, where Sunday = 0, Monday = 1, and Saturday = 6. This will work for any historical or future Julian Day, whether or not it can be converted to a NaiveDateTime object.

- `julian_day_to_datetime(jd: f64) -> Result<NaiveDateTime, ParsedError>`

Converts a valid Julian Day within a range of -9999-01-01 to 9999-12-31 to NaiveDateTime, assumed to be UTC. This is the same as `NaiveDateTime::from_jd()`, except it returns a `Result` rather than an `Option`.

## Traits

### JulianDay
- `to_jd(&self) -> f64`
- `from_jd(jd: f64) -> Option<Self>`

These methods convert to and from Julian day values to millisecond precision.

NB: Prior to version 0.4.3, all values were rounded to exact seconds.

### ToJulianDay
- `to_jd(&self) -> f64`

Implemented for `chrono::DateTime` in any time zone (`Utc`, `FixedOffset`, `Local` and others), so a timezone-aware value converts directly. A Julian Day is always in UTC, so the same instant gives the same result however it is expressed: `18:23:31+05:30` and `12:53:31Z` are one Julian Day.

```rust
use chrono::DateTime;
use julian_day_converter::*;

let local = DateTime::parse_from_rfc3339("2023-11-08T18:23:31+05:30").unwrap();
let jd = local.to_jd();
```

To go the other way, convert to `NaiveDateTime` and attach the time zone with Chrono: `NaiveDateTime::from_jd(jd)` gives the UTC date-time, `.and_utc()` makes it a `DateTime<Utc>`, and `.with_timezone(&tz)` expresses it in any other zone.

### WeekdayIndex
- `weekday_index(&self, offset_secs: i32) -> u8`
- `weekday_number(&self, offset_secs: i32) -> u8`

`weekday_index()` calculates the weekday index (Sunday = 0, Monday = 1 ... Saturday = 6) for UTC when `offset_secs` is zero. The solar timezone offset in seconds can be calculated from the longitude as 1º = 240 seconds, e.g., -3º (or 3ºW) would be -720.
This is consistent with Chrono's [`%w` format specifier](https://docs.rs/chrono/latest/chrono/format/strftime/index.html) and with JavaScript's `Date.getDay()` method.
The alternative `weekday_number(offset_secs: i32)` method returns a number from Monday = 1 to Sunday = 7, consistent with like-named methods in Java, C#, and ISO 8601. However, Python's `datetime.weekday()` is zero-indexed from Monday.

## Usage

```rust
use chrono::NaiveDateTime;
use julian_day_converter::*;

fn main() {
    // Convert a sample Julian Day value to a valid NaiveDateTime object and then use to_jd() for interoperability
    // with astronomical applications
    let sample_julian_day = 2459827.25;
    if let Ok(date_time) = julian_day_to_datetime(sample_julian_day) {
      let formatted_date_time_string = date_time.format("%Y-%m-%dT%H:%M:%S%.3fZ").to_string();
      println!("The Julian day {} is {} as ISO date-time", sample_julian_day, formatted_date_time_string);
    }
  
    let historical_jd = 2334317.39336563;
    // Convert to a NaiveDateTime object and then apply its format method
    if let Some(date_time) = NaiveDateTime::from_jd(historical_jd) {
      let formatted_date_time_string = date_time.format("%Y-%m-%dT%H:%M:%S%.3fZ").to_string();
      println!("The meteorite landed on Earth at {} Julian days or {}", historical_jd, formatted_date_time_string);
    }

    let historical_datetime = "1876-09-25T15:45:00";
    // Convert to a NaiveDateTime object and then apply its format method
    if let Ok(date_time) = NaiveDateTime::from_str(historical_datetime) {
      let jd = date_time.to_jd();
      println!("The date {} is {} in Julian days", historical_datetime, jd);
    }

    let prehistoric_julian_day = -190338.875;
    // Convert to a NaiveDateTime object and then apply its format method
    if let Some(date_time) = NaiveDateTime::from_jd(prehistoric_julian_day) {
      let formatted_date_time_string = date_time.format("%Y-%m-%dT%H:%M:%S").to_string();
      println!("An asteroid hit the Earth at {} Julian days or {}", prehistoric_julian_day, formatted_date_time_string);
    }

    let unix_timestamp = 169938309;
    // Does not require conversion to a NaiveDateTime object
    let jd = unixtime_to_julian_day(unix_timestamp);
    println!("All valid 64-bit integers can be converted to Julian days, e.g. {} is {} Julian days", unix_timestamp, jd);
    
    let julian_day = 2134937.3937f64;
    // Does not require conversion to a NaiveDateTime object
    let ts = julian_day_to_unixtime(julian_day);
    println!("Some historical and far-future Julian days may yield very big timestamp values e.g. {} is {} as a Unix timestamp", julian_day, ts);
}
```

### Constants

- `JULIAN_DAY_UNIX_EPOCH_DAYS`: **2440587.5**. The Julian day value at 1970-01-01 00:00:00 UTC

- `JULIAN_DAY_UNIX_EPOCH_WEEKDAY`: *4*. The weekday index for the Unix Epoch (1970-01-01 UTC) is Thursday (4)
- `JULIAN_DAY_MIN_SUPPORTED`: **-1_930_999.5**. Minimum Julian Day value date-time conversion via Chrono, -4713-11-24 12:00:00 UTC
- `JULIAN_DAY_MAX_SUPPORTED`: **5_373_484.499999**. Max Julian day value via Chrono, i.e. 9999-12-31 23:59:59 UTC

---

### Release Notes
#### 0.4.7
- **Bug fix:** `julian_day_to_weekday_index`, and with it `weekday_index()` and `weekday_number()`, returned Thursday for every date before 1970. They are now correct for any date. Results from 1970 onwards are unchanged.
- The minimum Chrono version is now 0.4.32, the first with `DateTime::from_timestamp_millis`, which this crate has used since 0.4.3. The manifest previously allowed 0.4.31, which does not compile.
- New `ToJulianDay` trait: `to_jd()` for `chrono::DateTime` in any time zone. The existing `JulianDay` and `WeekdayIndex` traits are unchanged.

### 0.4.6
Switched to MIT license.

#### 0.4.5 
In the core `julian_day_to_unix_millis` and `julian_day_to_unixtime` functions,  `.round()` is applied before casting `f64` to `i64` to minimise floating-point truncation errors during repeated float/integer casts.
`DateRangeConversionError` now implements `fmt` and `julian_day_to_datetime` validates the minimum and maximum bounds within a range. 
Thanks to [meteorgan](https://github.com/meteorgan) for these enhancements.

#### 0.4.4 
*Chrono 0.4.31+* is now added as a dependency with `default-features` set to false, letting developers decide which optional features they need. However, the *std* feature set is added as a dev-dependency for the integration tests and examples with the *format* method. Thanks to [Doug A](https://github.com/DougAnderson444) for that.

#### 0.4.3 
Two new functions were added to convert to and from unix timestamps as milliseconds and the core `NaiveDateTime::to_jd()` and `NaiveDateTime::from_jd(jd: f64)` methods now use `DateTime::from_timestamp_millis(millis: i64)` for millisecond precision.

#### 0.4.2 
0.4.0 streamlined the crate (see notes on earlier versions).

#### 0.3.3
The core `to_jd()` and `from_jd(jd: f64)` methods have been updated to ensure future compatibility with the *chrono* crate by replacing all calls to deprecated methods with the newer methods introduced in version 0.4.31, which is now the minimum supported version.

`NaiveDateTime::from_jd(jd: f64)` now only works within a range from `-9999-01-01T00:00:00` to `9999-12-31T23:59:59`. However, `unixtime_to_julian_day(timestamp: i64)` and `julian_day_to_unixtime(jd: f64)` work within a much wider range supported b i64 and f64 respectively.

A similar [julianday](https://crates.io/crates/julianday) crate exists to handle Julian days as integers and converts them to *chrono::NaiveDate* only. I developed this crate primarily to ensure interoperability with an [Astrological API server](https://github.com/neilg63/astro-calc-api) that leverages the [Swiss Ephemeris](https://github.com/aloistr/swisseph) calculation engine.

---

## Earlier versions

Versions before 0.4.0 had a date/time interpretation and correction function and trait able to handle ISO-like input strings with varying degrees of approximation. These have now moved to [fuzzy-datetime](https://crates.io/crates/fuzzy-datetime).

However, Chrono's `NaiveDateTime::parse_from_str(date_str: &str, fmt: &str)` is versatile enough for most purposes if all your input times follow the same format, as detailed in this overview of the crate's [strftime Module](https://docs.rs/chrono/latest/chrono/format/strftime/index.html#specifiers).

```rust
let historic_time_str = "04/11/1877 18:00";
let target_julian_day = 2406928.25;
let datetime_format = "%d/%m/%Y %H:%M";
if let Ok(dt) = NaiveDateTime::parse_from_str(&historic_time_str, datetime_format) {
  println!("{} is {} in Julian days", historic_time_str, dt.to_jd() );
  // should read: 04/11/1877 18:00 is 2406928.25 in Julian days
}
```
