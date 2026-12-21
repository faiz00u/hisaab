# Simple Hisaab

Personal income/expense tracker. Poora app ek hi file `index.html` (HTML, CSS, JavaScript) mein hai, aur cloud ke liye Supabase use hota hai.

## Setup

- **Hosting:** GitHub Pages (`main` branch, root folder)
- **Backend:** Supabase (`transactions` table, Row Level Security ke saath)
- **Auth:** Supabase Authentication → URL Configuration mein Site URL, website ka link hona chahiye

## Security

`index.html` mein sirf Supabase ki publishable key rakhein. Secret ya `service_role` key kabhi commit na karein.
