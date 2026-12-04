# W WORLD 07

Responsive multilingual (English, Kannada, Telugu) agriculture, dairy, sericulture, blog and travel website with WhatsApp ordering.

## Files
- `index.html` – website structure
- `style.css` – responsive design
- `script.js` – language switcher, products, cart, WhatsApp checkout and Supabase cocoon rates
- `SUPABASE_SETUP_KANNADA.md` – required free database and secure admin setup instructions

## Daily silk cocoon rates
The site displays white and yellow cocoon rates for Kolar, Shidlaghatta and Ramanagara. Rates are loaded from the shared Supabase database so all visitors see the same updates. Admin login is required to insert, edit or delete rates. Follow `SUPABASE_SETUP_KANNADA.md` once before use.

The Supabase project URL and browser-safe publishable key are configured in `script.js`. Never put a Supabase secret/service-role key in frontend code. Security is enforced by Row Level Security policies and the admin `app_metadata.role` claim.

## Publish free
Upload the contents of this folder to a GitHub repository and enable GitHub Pages in repository Settings → Pages.
