# Glasses by Martha — Cloudflare Pages + GitHub + Supabase

## 1. Set Up Supabase Backend
1. Create a free project at https://supabase.com.
2. Open **SQL Editor** and run `supabase/schema.sql`.
3. In **Authentication → Users**, create your secret admin user (email + password).
4. Copy that user's UUID and run:
   ```sql
   INSERT INTO admin_users (user_id, email) VALUES ('<USER-UUID>', '<YOUR-ADMIN-EMAIL>');
   ```
5. Open `index.html`, find `window.MARTHA_CONFIG`, and paste your `SUPABASE_URL` and `SUPABASE_ANON_KEY`.

## 2. Host on GitHub & Cloudflare Pages
1. Push `index.html`, `supabase/schema.sql`, and `README.md` to a GitHub repository.
2. In Cloudflare Dashboard → **Workers & Pages → Create → Pages → Connect to Git**.
3. Select your repository, leave **Build command** empty, and set **Build output directory** to `/`.
4. Deploy!

## 3. Secret Staff / Admin Login
There is **no** visible Admin link on the storefront. To open the staff portal:
- Visit `https://your-site.pages.dev/#/martha-portal` (or press `Ctrl + Shift + M` / `Cmd + Shift + M`).
- Sign in with your secret Supabase admin email and password to manage sales, take phone/WhatsApp orders, reply in the customer messaging portal, or call customers directly.
