# Google Business Profile: setup sheet

Everything to type into business.google.com, matching the website word for word.
Google compares the profile with the site, so keep these identical to `src/lib/site.ts`.

## 1. Account

- Go to business.google.com and sign in with a Google account the company owns.
  You can create one with the existing address `info@swiftsailship.com`
  (accounts.google.com, "Create account", "Use my current email address instead").
- Do not use a personal Gmail as the only owner. Add a second owner later as a backup.

## 2. Basic details

| Field | Enter |
|---|---|
| Business name | `Swift Sail Shipping L.L.C.` (no extra words like "Dubai" or "Freight Forwarder") |
| Primary category | `Freight forwarding service` |
| Additional categories | `Customs broker`, `Shipping company`, `Logistics service` |
| Do customers visit? | Yes, show the address |
| Address | Tanvi Business Centre, Office M-101, Abu Hail, Dubai, United Arab Emirates |
| Map pin | Drag it onto the Tanvi Business Centre building itself |
| Service areas | Dubai, Sharjah, Abu Dhabi, Ajman, Ras Al Khaimah, Fujairah, Umm Al Quwain |
| Phone | `+971 55 342 4700` |
| Website | `https://www.swiftsailship.com` |
| Opening date | 2011 |

## 3. Hours

| Day | Hours |
|---|---|
| Monday to Friday | 08:00 to 18:00 |
| Saturday | 09:00 to 14:00 |
| Sunday | Closed |

## 4. Business description (paste as is, 750 characters max)

```
Swift Sail Shipping L.L.C. is a freight forwarder and customs broker in Abu Hail, Dubai, working since 2011. We arrange sea freight in full containers (FCL) and shared containers (LCL) through Jebel Ali, Port Khalid and Khalifa Port, air freight through Dubai International (DXB) and Dubai World Central (DWC), UAE customs clearance through Dubai Customs' Mirsal 2 system, and project cargo for oversized and heavy loads. Importers, exporters and re-exporters can book one service or a full door-to-door shipment: we book the carrier, file the customs declaration and deliver to your door. Send the route, the weight and the volume for a freight quote, and we reply within two business hours during office hours.
```

## 5. Services (Edit profile > Services, one per line, with its description)

**Freight forwarding service**
- Sea freight, full container (FCL): 20ft and 40ft standard, 40ft high cube, flat rack and open top containers through Jebel Ali, Port Khalid and Khalifa Port.
- Sea freight, shared container (LCL): smaller loads consolidated with other shippers, so you pay for the space you use.
- Refrigerated containers: reefer containers for food, medicines and other goods that need a set temperature.
- Air freight: express and consolidated air cargo through DXB and DWC, including temperature-controlled cargo and dangerous goods.
- Project cargo: oversized and heavy loads on flat racks, open tops and low-bed trailers.
- Port handling and trucking: terminal charges, delivery orders and trucking between the port and your warehouse.

**Customs broker**
- Import customs clearance: the Mirsal 2 declaration, 5% duty and 5% VAT, and the gate pass.
- Free zone and transit declarations: transfers in and out of free zones such as JAFZA and DAFZA, and transit declarations.
- Permits and inspections: approvals from Dubai Municipality, TDRA and MOIAT where the goods need them.
- HS code classification: the right tariff code before the cargo arrives, so the duty is correct the first time.

## 6. Photos

- **Logo:** upload `logo-720.png` from this folder.
- **Cover and other photos: real photos only.** The photos on the website are from
  Wikimedia Commons. Do not upload them: Google removes stock photos and they count against the profile.
  Take these on a phone instead:
  - the building entrance and the Tanvi Business Centre sign
  - the office door at M-101 with the Swift Sail sign
  - the office inside, with the team at work
  - cargo you have handled (containers, loading, a warehouse) with your paperwork or branding visible

## 7. Verification (usually a video in the UAE)

Google may ask for a short, continuous video recorded on a phone, with no cuts. Plan it before you press record:

1. Start outside: the street sign or a landmark in Abu Hail, then the Tanvi Business Centre entrance.
2. Walk in and go to the office. Show the **permanent sign** with the company name on or next to M-101.
3. Inside: show the desk and the equipment you work with.
4. Show proof that you run the business: the trade license, or office keys opening the door.

What Google rejects:
- A virtual office, or a business-centre desk that is not staffed during the hours listed.
- No permanent sign with the company name.
- A business name that doesn't match the trade license.

Verification takes from a few days to two weeks. Don't edit the name, address or category while it's pending,
because each change restarts the review.

## 8. After the profile goes live

- Copy the **Maps link** (the "Share" button on the listing) and the **review link**
  ("Ask for reviews" in the profile). Send both so they can be added to the website:
  - `mapHref` in `src/lib/site.ts`, so "Find us" opens the real listing
  - `sameAs` in the business details on every page (`src/app/layout.tsx`), which tells Google the site and the listing are the same business
  - a "Leave a review" link on the site
- Ask recent customers for a review, a few each week. Reply to every review.
- Post an update once or twice a month (a new route, a customs rule change, a blog post).
