# CCS Student Portal (Week 14 Laboratory Activity)

A branded Django web portal built for **Python Programming 2** demonstrating Django Template Language (DTL) inheritance, reusable partials, static asset management, and accessible responsive UI design.

 Features
- Reusable Base Layout (`base.html`):** Shared header, logo, navigation bar (`partials/navbar.html`), main content block, and footer across pages.
- Home Page (`/`):** Displays the portal welcome banner and core student portal features.
- About Page (`/about/`):** Details the portal's purpose, intended users, and implemented accessibility features.
- Accessible & Responsive UI (`style.css`):** High-contrast color palette, keyboard skip-to-content link, visible focus outlines, descriptive image `alt` text, and mobile-friendly layout.

 Project Structure
```text
campus_portal/
├── manage.py
├── campus_portal/
│   ├── settings.py
│   └── urls.py
└── portal/
    ├── views.py
    ├── urls.py
    ├── static/portal/
    │   ├── css/style.css
    │   └── images/logo.png
    └── templates/portal/
        ├── base.html
        ├── home.html
        ├── about.html
        └── partials/navbar.html
