# AuraStay — 5-Star Front Desk & Travel Concierge Chatbot

An interactive, human-like **Hospitality & Tourism Receptionist AI** web application built as part of the **YuvaIntern Internship Program (Weeks 1–5)**. Designed around **Aria**, a warm 5-star hotel front-desk concierge, the application handles the complete guest journey—from proactive room recommendations and validated bookings to curated sightseeing itineraries, spa/dining slot reservations, front-desk operations, and live QA/telemetry monitoring.

---

## Live Demo

Once deployed via **GitHub Pages**, access your live application at:
```text
https://<your-github-username>.github.io/<your-repository-name>/
```

---

## Key Features & Reception Capabilities

### 1. Proactive Room Advisory & Validated Booking Engine (`#AUR-XXXX`)
* **Trip-Based Recommendations:** Tailors suite suggestions for romantic couples (*Ocean Panorama Suite*), families/groups (*Royal Family & Executive Villa*), and solo/business travelers (*Deluxe Garden Sanctuary*).
* **Multi-Step Guided Booking & Input Validation:**
  * Validates alphabetic guest names.
  * Blocks past or invalid calendar dates (`YYYY-MM-DD`).
  * Automatically computes check-out dates and enforces maximum room occupancy limits.
  * Supports add-ons (Pure-Veg dining preference, extra rollaway bed, 24/7 airport chauffeur) and calculates itemized taxes (`12%`).
* **Official Confirmation Voucher:** Issues a downloadable/copyable reservation voucher with a unique Booking ID (`#AUR-XXXX`).

### 2. Curated Travel Planner & Chauffeur Transfers (`#TRV-XXXX`)
* **1-Day, 2-Day & 3-Day Sightseeing Itineraries:** Interactive excursion packages (Heritage & Old Quarter Trail, Coastal & Sunset Cruise Retreat, Grand Family Explorer, and Evening Culinary Walk) with instant cab and guide booking.
* **24/7 Airport & Railway Transfers:** Flight/train tracking pickup reservations with meet-and-greet details.

### 3. Interactive Amenities & Wellness Reservations (`#AMN-XXXX`)
* Detailed catalog and instant time-slot reservations for:
  * **Serenity Ayurveda & Aromatherapy Spa**
  * **Saffron & Sea Rooftop Sky Lounge** (featuring dedicated Pure-Veg & Jain dining)
  * **Temperature-Controlled Infinity Pool**
  * **24/7 Pulse Fitness & Sunrise Yoga Studio**
  * **Executive Boardroom & 1 Gbps Fiber Lounge**

### 4. Human Front-Desk Operations (`#DSK-XXXX`)
* **Digital Express Check-In:** Verifies reservation IDs and activates digital suite keys.
* **Guest Services:** Instant dispatch for Late Check-Out (`1:30 PM`), Bell Desk luggage storage, Pure-Veg In-Room Dining, Housekeeping requests, and live escalation to the Duty Front Desk Manager.
* **Live Guest Folio & Itinerary Sidebar:** Tracks all confirmed rooms, travel passes, amenity slots, and itemized grand totals in real time with one-click cancellation.

### 5. Internship QA Testing & Live Telemetry Console (Weeks 4–5)
* **Real-Time Session Metrics:** Tracks total messages, confirmed rooms, travel plans, intent resolution percentage, and fallback rate.
* **NLU Intent & Entity Inspector:** Displays detected intents, confidence scores, and extracted JSON entities for every message.
* **1-Click Automated QA Test Scenarios:** Built-in test triggers for Happy Path Booking, Past Date Validation Guard, Room Capacity Overflow, Travel Plan Confirmation, Amenity Slot Booking, and Manager Escalation.

---

## Tech Stack

* **Frontend:** Semantic HTML5, Vanilla JavaScript (ES6+ State & NLU Engine)
* **Styling & UI:** Tailwind CSS (CDN), Google Fonts (*Playfair Display* & *Inter*), Font Awesome 6
* **Deployment:** Zero-build single-file architecture (`index.html`), ready for GitHub Pages, Netlify, or Vercel.

---

## Project Structure

```text
├── index.html   # Complete single-file application (UI, NLU engine, booking flows, QA console)
└── README.md    # Project documentation & deployment guide
```

---

## Internship Milestone Alignment (Weeks 1–5)

| Week | Milestone Focus | Implementation in AuraStay |
| :--- | :--- | :--- |
| **Week 1** | Industry Analysis & Scope | Comprehensive hotel reception, travel planning, and guest service workflows |
| **Week 2** | Conversation Flow Design | Multi-turn state machine for room booking, sightseeing plans, and spa/dining slots |
| **Week 3** | Personality, Tone & UX | *Aria* 5-star concierge persona, luxury palette, rich cards, and contextual quick-reply chips |
| **Week 4** | Testing, Validation & Edge Cases | Past-date blocking, capacity overflow checks, graceful fallback, and 6 one-click QA tests |
| **Week 5** | Deployment & Live Analytics | Production-ready single-file deployment, live NLU inspector, and session telemetry KPIs |

---

## Running Locally

No build tools or package installations are required:
1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Safari, Firefox).