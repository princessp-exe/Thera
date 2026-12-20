# Thera

TheraCare is a PHP web application for physical therapy appointment booking and administration.

## Explore the project

| Area | Entry point | Purpose |
| --- | --- | --- |
| Public website | [index.php](index.php) | Service information and navigation |
| Authentication | [authentication/](authentication/) | Login, signup, logout, and database configuration |
| Patients | [patients/booking.php](patients/booking.php) | Book, view, cancel, and reschedule appointments |
| Therapist dashboard | [therapist/dashboard.php](therapist/dashboard.php) | Therapist-facing dashboard |
| Administration | [admin/](admin/) | Appointment, patient, and therapist management pages |
| Reports | [admin/reports.php](admin/reports.php) | Appointment counts, statuses, and summary statistics |
| Treatments | [treatments/](treatments/) | Treatment information pages |

## Technology

The source uses PHP, MySQL through `mysqli`, JavaScript, and Tailwind CSS. The public landing page loads Tailwind through a CDN.

## Local setup considerations

- A PHP-capable web server and a MySQL database are needed for database-backed pages.
- The source references a database named `theracare`; connection settings appear in `authentication/config.php` and some individual pages.
- Several links and asset paths assume the application is served under `/TheraCare/`.
- This repository does not currently include a SQL schema or database import file, so cloning it alone is not sufficient to reproduce the complete application. Obtain the matching database schema before attempting a full local setup.
