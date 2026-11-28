BAKER & BITES - UPDATED WEBSITE

Open index.html in a browser to preview the site. Keep the entire folder together when uploading it to hosting.

Recent design updates:
- Added the supplied Baker & Bites logo to the navbar and footer across the site.
- Added a playful hover animation to the logo.
- Added a full-width looping bakery video background to the home hero.
- Reworked the home-page Our Story section and polished the dedicated About page.
- Standardized heading typography across pages.
- Added a global product search across all categories, with Low-to-High and High-to-Low price sorting.
- Added Facebook, Instagram and TikTok icon links with hover effects in every footer.
- Contact: Call us card fixed (number on one line, tap-to-call link).
- Home: removed the B & B badge from the hero.
- Birthday Surprises: new Celebration Cakes container (Birthday, Anniversary, Bridal Shower, Baby Shower) with styles, themes, sizes and flavours; choices pre-fill the cake request form.
- Footer logo: wiggle + glow animation on mouse hover.

The site remains a static front-end demo. Cart, order and feedback data are stored in the visitor's browser; orders are not transmitted to a bakery/admin system and no online payment is processed. A backend/database and payment integration are needed for live order fulfilment.

Latest updates:
- Background picture on every inner page (cakes, bread, cupcakes, etc.); home page keeps the hero video only.
- Form validation now shows a styled alert popup instead of the browser's basic bubble.
- Custom cake request: animated "Request Accepted" popup.
- After an order: foodpanda-style live tracking (confirmed > preparing > rider assigned > on the way > delivered) with a side route map. Tracking is a demo simulation; real tracking needs a backend.
- New file: assets/js/bb-extras.js
- Footer scrolling line now shows opening hours (10 AM - 10 PM), home delivery and Cash on Delivery.
- Bank Transfer removed; only Cash on Delivery remains.
- Same aesthetic cake background (assets/images/bg-cake.svg) on every inner page; home keeps the video.

Video + card motion update:
- assets/videos/celebration-cake.mp4 (from vedio_2) -> Cakes page + Home "A peek into our kitchen"
- assets/videos/pastry-counter.mp4 (from vedio_4) -> Pastries, Donuts + Home "A peek into our kitchen"
- Hero video and Our Journey video play in slow motion (data-slow in HTML). Change the number to adjust speed (1 = normal).
- Kitchen film (hero-video.mp4) added to the About page.
- Card animations: assets/css/bb-motion.css and assets/js/bb-motion.js

Video placement (spread across the site):
- Home: hero (hero-video), custom cake section background (celebration-cake), Our Journey (story-video), bottom call-to-action background (pastry-counter)
- Cakes: celebration-cake | Bread: kitchen-film | Cupcakes: story-video
- Pastries + Donuts: pastry-counter | About: kitchen-film + story-video
- Contact: kitchen-bg (full-page video background) + pastry-counter panel at top
- Reviews: celebration-cake (blurred full-page video background) + story-video panel at top

Round 3:
- Our Story video (our-story.mp4) in Home "Our Journey" container and About hero
- Page background = cookies + coffee photos (assets/images/bg-cookies.jpg, bg-coffee.jpg)
- Home now has only 2 videos (hero + Our Journey)
- "Merch" renamed to "Merchandise"; ribbon + filter chips added; mug image replaced with assets/images/mug.svg (original file was missing)
- Reviews page: moving review line (marquee), bigger sections, video behind reviews; Contact enlarged
- Slow-motion videos are baked in (hero-slow.mp4, celebration-cake.mp4, pastry-counter.mp4, our-story.mp4)

Round 4:
- Bigger navbar; Menu opens on click/tap with all options (2-column panel, works on mobile)
- Click/tap any product card -> full-screen viewer (image, description, price, quantity, add to cart, save, prev/next)
- Contact form: customer's message shown in a popup and saved in a "Messages sent from this device" list (stored in the browser)
- Bigger cards on all pages (3 per row, home picks 2 per row, steps/benefits/story cards larger)
- New pages: namkeen.html (Nimko & Namkeen) and bakery-items.html (Bakery Items) with illustrated images in assets/images/items/
  Edit names, prices and descriptions directly in those HTML files (and assets/js/catalog.js for search).
- Home page: new "Something for every craving" category tiles

Responsive + home cleanup update:
- New file assets/css/bb-responsive.css (linked last on every page): compact mobile navbar, 2x2 'How ordering works' steps, tablet/phone grids, full-width cart on phones, 16px form inputs, no horizontal scroll.
- Home page: removed the card sections (3 highlight cards, 'Something for every craving' category cards, 'A few things we love' product cards, 'Moments worth celebrating' and 'Pick a favourite corner' cards).

Home hero video update:
- Home hero now plays assets/videos/home-hero.mp4 (poster: home-hero-poster.jpg). The old hero-slow.mp4 is no longer used on the home page (other pages still use it).

Responsive audit fixes:
- Navbar fits on one row at 901-1180px; contact/feedback cards no longer clipped on phones/tablets; merch ribbon no longer causes sideways scroll.

Hamburger menu (mobile/tablet <= 900px):
- New assets/js/bb-nav.js + end of assets/css/bb-responsive.css: logo left, Saved/Cart icons with count badges and a hamburger button on the right; links open in a drop-down drawer (Menu expands to all categories). Closes on link tap, outside tap, Esc.
