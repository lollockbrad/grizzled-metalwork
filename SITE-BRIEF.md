# Steelman Metal Art — Site Brief (for any Muse working on this site)

This file tells any assistant working on this repo how the site works and
what the rules are. Read it before changing anything.

## What this is
Website for Ken Steelman — one-of-a-kind handmade metal art, sold at
farmers markets and shows. Live at https://steelmanmetalart.com.
Repo: lollockbrad/grizzled-metalwork. Vercel project: steelman-metal-art.
Push to `main` = published live in about 30 seconds (Vercel auto-deploys).

## How to publish
- Text changes: push the edited files to `main` (GitHub connection).
- Photos: upload through GitHub's web upload page into `images/`, then
  push the page that references them. Web-size photos first (max 1200px,
  strip EXIF/GPS, quality 85).
- After every push, check the live URL with a fresh load — never trust a
  preview. The site uses clean URLs (contact.html serves at /contact).

## Ken's rules — do not break these
- Never publish Ken's home street address anywhere on the site —
  pages, files, or images (Bradley's rule, Dec 1, 2026). The public
  location is "Oakridge, Oregon" only. The Dec 5 venue address is
  public and stays.
- Metal only, no wood. Remove any wood/woodworking reference.
- In-person pickup only, no shipping (all steel, too heavy to ship).
- Shop name is Steelman Metal Art (not Grizzled Metalworks).
- No five-color footer stripe. No red-white-blue flag-rule strip.
- No "Ken's Business Card" section on the Contact page.
- No Shop / Etsy placeholder until Ken provides an actual shop link.
- Nothing invented: no fake pieces, prices, contact details, reviews,
  or market dates. Everything traces to what Bradley or Ken confirmed.
  (A handwritten price tag visible in a photo is NOT a published price.)

## Public facts (safe to use — Ken supplied these himself)
- Ken Steelman, Oakridge, Oregon (home street address is never
  published — see rules above)
- Phone 909/503-2177, email steelmankenneth@yahoo.com
- Show: XMAS Extreme Metal Art Show, Sat Dec 5, 2026, 1:00–5:00 PM,
  So Metal Global Headquarters, 76296 Industrial Park Way, Oakridge, OR.
  Admission is free.
- Ken: 35 years with So. Cal. Gas, retired to Oakridge. Motorcycle man,
  hunter, proud American. In 3 words: funny, witty, crafty. Favorite
  piece: the Motorcycle Trike (full trike from scrap — V-twin engine,
  chain drive, ape hangers).
- Voice: the Salvager, the Craftsman, the Character — grizzled, funny,
  stubborn. First-person Ken voice where the page says so.

## Do not delete or move
- `google649ccbd0a434658a.html` at the site root — Search Console
  verification file. The site loses verification without it.
- `sitemap.xml` — update it when a page is added or removed.

## The dragster build page
`dragster.html` follows Ken's 1/12 scale top fuel dragster build, newest
entry first, Ken's own photo and his own words each time. When Ken sends
a new photo, add a new dated entry at the top — never rewrite old entries.

## Selling pieces (Available section)
Ken sells one-of-a-kind pieces in person — no cart, no checkout, no
shipping. The gallery page has an "Available Pieces" section
(`gallery.html#available`) with the buying path: find it → call or email
Ken → pick it up in person.

The site publishes no hold policy (removed Dec 1, 2026). Don't add
first-come-first-served, deposit, or hold-duration language unless Ken
or Bradley asks for it.

- To list a piece for sale: add a card to the `#available-grid` in
  gallery.html (the HTML comment there has the exact pattern) with an
  `Available` badge, the piece's photo, its name, its price in
  `<p class="price">`, and one line about the piece.
- Prices come from Ken only. Never guess a price, and never treat a
  price tag visible in a photo as a published price. A piece is only
  "Available" once Ken confirms it is for sale.
- When a piece sells: remove its card from the Available grid. The
  piece stays in its gallery group below as part of Ken's body of work.
- Ken's whole job: name a price per piece, and say when one sells.
  Keep it that light.
