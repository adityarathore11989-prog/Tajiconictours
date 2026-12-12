# TajIconicTours

Heritage & cultural tour booking web application and connected Admin Studio for **TajIconicTours** (Agra, Delhi, Jaipur, and North India tours), built with zero external runtime dependencies using Python 3 (`http.server` + SQLite), HTML5, CSS3, and modular JavaScript.

## Features

- **Public Storefront (`index.html`, `tour-packages.html`, `tour-detail.html`, `booking.html`, `gallery.html`, `blog.html`, `about.html`, `contact.html`, `faq.html`):**
  - 15 curated tour packages across *Taj Mahal Tours*, *Same Day Tours*, and *Golden Triangle Tours*
  - Multi-currency display switcher (`USD $`, `INR ₹`, `EUR €`)
  - Interactive Quick Tour Finder, wishlist saving, gallery lightbox, and detailed timed itineraries
  - **Pay-First & Host-Confirmed Checkout:** Customers submit advance payment references during checkout (`Awaiting Host Confirmation`), and reservations are confirmed directly by the host inside the Admin Panel
- **Connected Admin Studio (`admin.html`):**
  - Dashboard analytics & revenue KPIs
  - Live Tour & Feature Manager (create/delete tours, add/remove highlights, inclusions, exclusions, and itinerary stops)
  - Image & Gallery Studio (upload local JPG/PNG/WebP photos to `assets/images/uploads/` and publish to the website gallery)
  - Bookings Manager with one-click **Confirm Booking** host approval, guide assignment, and operator notes
  - Trip Inquiries, Traveler Review moderation, and live Theme Customizer (`Royal Sapphire & Mughal Gold`, `Taj Sunset Amber & Indigo`, `Peacock Emerald & Marble`)

## Quick Start

```bash
python server.py --port 8080
```

Then open:
- Storefront: `http://127.0.0.1:8080/`
- Admin Studio: `http://127.0.0.1:8080/admin.html` (Default login: `admin@tajiconictours.com` / `TajAdmin@2026`)
