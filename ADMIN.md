# Ziva Jewels admin

Open /admin/ after deployment. Sign in with an existing Supabase account explicitly added by the project owner to public.ziva_admin_users. Do not grant admin to unknown accounts. Products and photos are stored in Supabase; publishing needs no Netlify rebuild. CSV imports create drafts; add photos per product. Stock is displayed and checked in the cart but checkout does not atomically reserve inventory. Existing COD order flow remains. Replaced photos are retained in storage; monitor quota.
