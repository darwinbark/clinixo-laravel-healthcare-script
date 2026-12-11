# Installing Clinixo

Clinixo installs entirely through the browser. No shell or SSH access is required.

**🎬 Video guide (click to play):**

[![Clinixo healthcare script video walkthrough](https://img.youtube.com/vi/ZnzZ3gVqoo0/hqdefault.jpg)](https://www.youtube.com/watch?v=ZnzZ3gVqoo0)

## Requirements

- PHP 8.2 or newer with the standard Laravel extensions
- MySQL 5.7+ or MariaDB 10.3+
- Shared hosting (cPanel, Plesk, DirectAdmin, Hostinger) or a VPS
- A Clinixo licence key from https://www.darwinbark.com/clinixo

## Steps

1. Upload the Clinixo package to your hosting and point your domain at it.
2. Create an empty MySQL/MariaDB database and user.
3. Open your domain in a browser. The installer starts automatically.
4. The installer then:
   - verifies your licence key
   - checks the PHP version and extensions
   - checks that `storage/` and `bootstrap/cache/` are writable
   - tests the database connection live
   - asks you to create your own super admin account
5. Log in, switch on the modules you need, add clinics, doctors, services and timings, then connect a payment gateway and your WhatsApp templates.

## Licensing

Licensing runs through Darwinbark's LicenseBox: activation, cached verification with an offline grace period, deactivation and update checks. The admin **License Center** shows licence status and type, version, registered domain, installation ID, support expiry and active modules.

## Healthcare Data Pack

A fresh install includes a baseline catalogue of specializations, categories and services, plus a small demo dataset. The larger Healthcare Data Pack is licensed separately and imports through a resumable, chunked pipeline.

Questions or a quote: https://www.darwinbark.com/clinixo
