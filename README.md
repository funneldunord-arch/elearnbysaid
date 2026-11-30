# E-Learn by Said

An Arabic (`dir="rtl"`) e-learning landing page and curriculum showcase built for **E-Learn by Said** (*من الفكرة إلى الأكاديمية الرقمية*), designed to guide educators and creators step by step from planning and designing an online course to launching and marketing a digital academy.

## Features

- **RTL Arabic Layout**: Built with `<html lang="ar" dir="rtl">` and the `Cairo` Google Font for readable Arabic typography.
- **Responsive Design**: Styled with Tailwind CSS (via CDN) with a custom color palette (`primary`, `secondary`, `accent`) and a collapsible mobile navigation menu (`#mobile-menu`).
- **Scroll Animations**: Uses GSAP (`3.12.2`) and `ScrollTrigger` for smooth section reveal animations, plus a floating back-to-top button.
- **Interactive FAQ Accordion**: Expandable/collapsible FAQ items powered by vanilla JavaScript.
- **Curriculum & Program Sections**:
  - Hero section with free session CTA
  - Course curriculum modules (`#courses`) and program breakdown (`#services`: content planning, visual design, linking & follow-up, marketing)
  - Program benefits (`#features`), instructor profile (`#about`), FAQ (`#faq`), and contact/footer (`#contact`)

## Running Locally

Because this is a static single-page HTML project, no build step is required:

1. Clone the repository:
   ```bash
   git clone https://github.com/funneldunord-arch/elearnbysaid.git
   cd elearnbysaid
   ```
2. Open `index.html` directly in your browser, or serve the folder with any static server:
   ```bash
   python3 -m http.server 8000
   ```

## Customization

Edit `index.html` to replace the placeholder values with your own details:

- **Booking / Session Link**: Replace `YOUR_WIX_URL_HERE` in the CTA links with your scheduling or landing page URL.
- **Analytics & Tracking**: Replace `YOUR_GA_ID`, `YOUR_PIXEL_ID`, and `YOUR_TIKTOK_PIXEL_ID` in `<head>`, or remove those tracking snippets if not needed.
- **Instructor Image & Branding**: Add your local `said halhoul image .jpg` and `favicon.ico` assets or update their paths in `index.html`.
- **Theme Colors**: Adjust `tailwind.config` inside `<head>` to customize `primary`, `secondary`, and `accent` colors.
