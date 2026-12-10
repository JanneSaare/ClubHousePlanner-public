# Changelog

All notable changes to this project are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]
### Fixed
- A booking whose fee is 0 (typed, or from the standard fee) is now treated as free of charge: it is confirmed straight away instead of waiting for a payment. Before, only the "Free of charge" tick-box did this and a fee of 0 sent the payment email.
- Free bookings get their own confirmation email ("Confirmed – free of charge") instead of the one that says the payment has been received.

## [1.0.0]
### Added
- Public month calendar (`[clubhouse_calendar]`) showing booked and preliminary periods without personal data.
- Booking request form (`[clubhouse_booking_form]`) with calendar date pre-fill.
- Housekeeper approval workflow: request, approve, awaiting payment, confirmed, denied, cancelled.
- "Club House Housekeeper" user role.
- Editable HTML email templates with placeholders, including optional key box code.
- Payment instructions, Swish support, booking reminders and booking history.
- Swedish (`sv_SE`) translation.
