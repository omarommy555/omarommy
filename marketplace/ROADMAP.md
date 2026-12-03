# AutoMarket product roadmap

## MVP frontend (included)
- [x] Multi-dealer vehicle catalogue with illustrative sample listings
- [x] Search by make, model, dealer and location
- [x] Filters for make, body type, location and maximum TZS price
- [x] Sorting by price and year
- [x] Listing detail modal and WhatsApp enquiry link
- [x] Local saved listings
- [x] Dealer recruitment section and responsive layouts

## Dealer portal (next)
- Dealer registration and authenticated dashboard
- Business profile and contact management
- Add, edit, pause and mark-sold vehicles
- Multiple vehicle photos with secure upload
- Listing review/approval and enquiry inbox
- Dealer analytics and subscription plans

## Admin and trust
- Verify dealer documents before issuing a verified badge
- Moderate listings and handle buyer reports
- Role-based permissions and audit log
- Server-side validation, rate limits and abuse controls
- Privacy policy, terms and secure backups

## Suggested data model
- accounts(id, email, password_hash, role, created_at)
- dealers(id, account_id, business_name, phone, region, verification_status)
- vehicles(id, dealer_id, make, model, year, price_tzs, mileage_km, transmission, fuel, body_type, region, status, description)
- vehicle_images(id, vehicle_id, storage_key, sort_order)
- saved_vehicles(account_id, vehicle_id)
- enquiries(id, vehicle_id, buyer_contact, message, created_at)
- listing_reports(id, vehicle_id, reporter_contact, reason, status)

## Suggested stack
Next.js + TypeScript, PostgreSQL, authenticated dealer/admin roles, private object storage with signed uploads, managed hosting and error monitoring. Keep secrets off the browser.
