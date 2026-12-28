# Birhanu Abebe General Contractor (BAGC) Website

Flask website for Birhanu Abebe General Contractor (BAGC) with a private admin dashboard and individual public pages.

## Public pages
- `/` — Home page with an automatic project-photo carousel
- `/about` — About the company
- `/services` — Enabled services
- `/services/<service_id>` — Service-specific project portfolio
- `/projects` — All projects and status filters
- `/projects?status=Completed` — Completed projects (also `Ongoing`, `Pending`, `Other`)
- `/projects/<project_id>` — Project description and automatic multi-photo gallery
- `/news` and `/news/<news_id>` — News list and news detail/gallery
- `/vacancies` — Published vacancies and application forms
- `/contact` — Contact details, social links and contact form
- `/login` — Admin login (also `/admin`)
- `/admin/dashboard` — Admin dashboard

## Run locally
```bash
pip install -r requirements.txt
python app.py
```

Set `ADMIN_USERNAME`, `ADMIN_PASSWORD`, and `SECRET_KEY` in the environment before deployment. Do not use the development fallback password in production.

## Render persistent storage — required for saved admin edits

Render web-service filesystems are temporary unless a Persistent Disk is attached. This app stores **all admin-entered content** (services, descriptions, statistics, clients, social links, news, projects, vacancies and contact details) in SQLite at `DATA_DIR/bagc.db`, and stores uploaded images/files in `DATA_DIR/uploads/`.

For the existing live service at `bagc-5qks.onrender.com`, open **Render Dashboard → your BAGC web service → Disks** and attach a **Persistent Disk** mounted exactly at `/var/data` (1 GB is configured in `render.yaml`). Under **Environment**, set `DATA_DIR` to `/var/data`, then save and redeploy. Keep the same disk attached on future deploys. The `render.yaml` describes the disk for Blueprint deployments, but adding this file to GitHub does **not** automatically attach a disk to a service that was created manually.

This version defaults to `/var/data` on Render when `DATA_DIR` is not set and prints a storage startup notice. If the persistent disk is not writable, the app will fail clearly rather than pretending uploaded content is safely persistent. Locally it uses the project `data/` directory.

**Important:** A persistent disk protects changes going forward; it cannot recover content already lost from an ephemeral deployment. Back up any existing database/uploads before changing storage. If you already have important content in the current live instance, export or back it up before attaching/changing disks, then migrate it to `/var/data`.

## Admin usage
1. Sign in at `/login`.
2. Upload the company logo in Website Content. The logo is used in the login screen, public header/footer and admin sidebar.
3. Add services and choose whether they are visible.
4. Add projects with a category, description, status and multiple images. Visitors can open each project and step through its photo gallery. The homepage “Our work in focus” slideshow automatically rotates through images from projects marked Completed.
5. Publish news with multiple images and manage vacancies and contact messages.
6. Add social URLs in Website Content; valid links appear on the Contact page and in the site footer.

The supplied official BAGC logo is included at `static/images/bagc-logo.jpg`. Upload a replacement logo from Admin > Website Editor if needed. The office building photograph can also be uploaded in Website Editor and is displayed on the Contact page.

## Additional public pages
- `/vision`, `/mission`, and `/values` are individual company-information pages. Their headings and descriptions can be edited from **Admin > Website Editor**.
- `/tender` is the public tenders/procurement information page; its heading and description are editable from the admin panel.
- `/media` automatically displays uploaded project and published-news photographs.
- The home page has a static branded hero followed by the “Our work in focus” slideshow. This slideshow uses images only from projects marked **Completed** and changes automatically. Add photographs and mark the project status **Completed** in **Admin > Projects & Gallery** to populate it. The home page also includes a “Welcome to Birhanu Abebe General Contractor (BAGC)” introduction, recent news cards, a “Got a question?” contact section, and a footer with the site map, three latest news links, and contact details.

If a service detail page previously returned an Internal Server Error, the detail route now passes the public settings required by the shared header/footer. Startup migrations also normalize the service table columns used by the current app.
