# StitchCraft Tailors

Website **#44 of the 100 Websites Challenge** — a complete, professional
website for a tailor and dress-design studio in Lahore, Pakistan.

Built by **Abdullah Mahmood**.

## What it is

A six-page tailor website for **StitchCraft Tailors**:

- **Home** (`index.html`) — hero, why StitchCraft, most-loved outfits
  preview, client stories, order banner
- **Portfolio** (`portfolio.html`) — nine outfits with fixed Rs. prices
  and a filter by occasion (All / Wedding / Formal / Everyday / Ladies):
  Sherwani (Rs. 25,000), Bridal Lehenga (Rs. 45,000),
  3-Piece Suit (Rs. 18,000), Pant Coat (Rs. 22,000),
  Kurta Shalwar (Rs. 6,500), Waistcoat (Rs. 8,000),
  Ladies Salwar Kameez (Rs. 7,500), Formal Shirt (Rs. 4,500),
  Alterations (from Rs. 800)
- **Measurements** (`measurements.html`) — step-by-step measuring guide
  and a form (chest, waist, hip, shoulder, sleeve, collar, lengths)
  saved in the visitor's browser and pre-filled into the order notes
- **Order** (`order.html`) — three clear steps: pick outfit & fabric,
  see the price live, then submit. Fabric choices (Cotton included,
  Wash & Wear +Rs. 1,500, Wool +Rs. 8,000, Silk +Rs. 12,000, own fabric)
  and extras (Hand Embroidery Rs. 5,000, Express 3-Day Delivery
  Rs. 3,000, Home Pickup & Delivery Rs. 500) update the total live; a
  submitted order gets a reference like `SC-XXXXXX` and a one-tap
  WhatsApp confirmation to the studio
- **About** (`about.html`) — the studio's story (founded 2016), four
  master tailors: Ahmed Raza (Master Tailor, 22 yrs), Bilal Ahmed
  (Suit Specialist, 15 yrs), Ayesha Khan (Ladies Designer, 12 yrs),
  Omar Sheikh (Embroidery Specialist, 10 yrs); three packages:
  Festive Rs. 25,000, Business Rs. 30,000, Wedding Rs. 60,000;
  and FAQs
- **Contact** (`contact.html`) — 1st Floor, Plaza 8, Main Boulevard,
  Gulberg III, Lahore. Mon–Sat 10:00 AM – 9:00 PM, Sun
  11:00 AM – 7:00 PM. Studio reception 0300 456 7890,
  hello@stitchcraft.pk, Google Maps directions, and an inquiry form

## How to run locally

No build step and no backend. Any static server works:

```bash
# Option 1 — Python (from this folder)
python3 -m http.server 8000
# then open http://localhost:8000

# Option 2 — just open index.html in a browser
```

Google Fonts (Manrope + Playfair Display) load from
fonts.googleapis.com; the site falls back to system fonts offline.

## Project structure

```text
.
├── index.html            # Home
├── portfolio.html        # Outfits + prices + occasion filter
├── measurements.html     # Measuring guide + save-your-measurements form
├── order.html            # Order steps, live estimate, reference + WhatsApp
├── about.html            # Story, tailors, packages, FAQs
├── contact.html          # Hours, location, inquiry form
├── assets/
│   ├── css/
│   │   └── style.css     # All styles (responsive, light + dark)
│   ├── js/
│   │   └── script.js     # Menu, filters, order form + live estimate
│   │                     # + reference + WhatsApp, measurements save,
│   │                     # inquiry form, FAQ, hours highlight
│   └── img/
│       ├── img-01.jpg    # Hero — tailor studio interior
│       ├── img-02.jpg    # Master tailor measuring a client
│       ├── img-03.jpg    # Embroidered sherwani on a mannequin
│       └── img-04.jpg    # Bridal lehenga with gold embroidery
├── README.md
└── .gitignore
```

## Notes

- Orders are front-end only: the form validates the required fields
  and shows an on-page confirmation. There is no server or database.
- Prices, tailors, hours and contact details are the studio's own
  content from the finished website — please update them here if the
  studio changes them.

## Challenge

This is website #44 in Abdullah Mahmood's **100 Websites Challenge**
— one professional business website at a time, following the
"Top 100 Business Website Ideas for Pakistan" list.
