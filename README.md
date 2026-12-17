# mvkotari

mvkotari is a demo platform for booking rooms by the night in the Maldives, for Maldivians. Hosts can list a room in their home, a guesthouse room or a whole apartment. Guests search by island and ward, check availability, send a booking request and pay by bank transfer or on arrival. Guests and hosts talk on WhatsApp.

All prices are in MVR. The listings, hosts and existing bookings in this build are sample data.

## Features

- **Search:** by island and ward (Malé, Hulhumalé, Addu City and Fuvahmulah wards), dates, number of guests, stay type and maximum price
- **Map view:** a schematic map of the atolls with a pin for each island showing how many stays it has and the lowest price
- **Room page:** illustrations, amenities, house rules, location, and an availability calendar with booked nights crossed out
- **Booking request:** guests confirm they will show a Maldivian ID card at check-in, then choose to pay in advance by transfer or pay on arrival
- **Transfers:** the guest sees the host's bank account and a booking reference, and taps "I've paid" to tell the host
- **WhatsApp:** links to chat with the host or the guest, with the message already written
- **Owner dashboard:** accept or decline requests, mark transfers as received, see expected earnings and how many nights are booked over the next 30 days
- **List your room:** owners add a room with island, ward, price, WhatsApp number and bank details

## Running it

Everything is in the single file `index.html`, with no build step.

- **On your computer:** open `index.html` in a browser.
- **On GitHub Pages:** in the repo, go to Settings → Pages, choose "Deploy from a branch", pick `main` and `/ (root)`, and save. The site will appear at `https://<your-username>.github.io/<repo-name>/`.

Outside Claude, bookings and new listings are saved in each visitor's own browser (localStorage). The shared live database, where a booking on one device appears instantly on the owner's dashboard on another, works only in the hosted Claude version. A production build needs a backend.

## Toward production

- A backend and database for listings, bookings and users (for example Supabase or Firebase)
- Sign-in by phone number with OTP for guests and owners
- Notifications to owners through the WhatsApp Business API or SMS
- Owners uploading real photos of their rooms
- An online payment gateway (for example BML Connect) later, alongside transfers
