# Changelog

All notable changes to MMM-GoodWe are documented in this file.

## [12.1.1] - 2026-11-30

### Fixed

- Fixed missing daily, weekly, monthly, yearly and lifetime energy production values.
- Fixed SEMS+ API error A0400 by requesting energy periods separately.
- Improved handling of individual energy request failures to preserve available energy data.

### Changed

- Improved API error reporting with HTTP status and SEMS+ error codes.
- Improved error handling and code readability.
- Removed temporary energy counter diagnostic logging.
- Documented SEMS+ telecounting request requirements.

### Validation

- Tested with GoodWe GW1500XS and GW3000D inverters.
- Successfully retrieved all five energy counters for both inverters.
- Passed all eight dashboard functional checks.
- Completed 30 consecutive successful refresh cycles over 2 hours and 25 minutes.
- Confirmed continued operation of alarm monitoring.

### Compatibility

- No configuration changes required.
- Existing credentials and dashboard settings remain unchanged.

## [12.1]

### Added

- SEMS+ API integration.
- Live inverter power monitoring.
- Daily, weekly, monthly, yearly and lifetime energy production display.
- SEMS+ alarm monitoring and alarm history.
- Secure server-side credential management.
- Compact energy dashboard.

### Changed

- Improved dashboard layout and responsiveness.
- Improved alarm visibility.
- Separated alarm polling from solar data refresh.
- Added support for native Node.js fetch.

---

Earlier changes are available in the Git commit history.