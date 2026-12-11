# Clinixo – Laravel Healthcare & Clinic Management Script

**Clinixo** is a self-hosted Laravel 11 healthcare script for clinics, hospitals and healthcare marketplaces: doctor and clinic management, appointment booking, a multi-vendor provider marketplace, wallet and commissions, and WhatsApp notifications.

**▶ Live demo:** https://clinixo.darwinbark.com
**🎬 Video walkthrough:** https://www.youtube.com/watch?v=ZnzZ3gVqoo0
**🛒 Full version, licence & quote:** https://www.darwinbark.com/clinixo

> This repository contains documentation, screenshots and installation notes. The commercial script, with full source code, is licensed at [darwinbark.com/clinixo](https://www.darwinbark.com/clinixo).

[![Clinixo healthcare script video walkthrough - click to play](https://img.youtube.com/vi/ZnzZ3gVqoo0/hqdefault.jpg)](https://www.youtube.com/watch?v=ZnzZ3gVqoo0)

![Clinixo healthcare marketplace booking platform](https://www.darwinbark.com/assets/uploads/media-uploader/clinixo-healthcare-marketplace-booking-platform.jpg)

## At a glance

- Laravel 11 / PHP 8.2+, MySQL 5.7+ or MariaDB 10.3+, Vue 3 + Tailwind CSS
- Browser web installer that runs on shared hosting (cPanel, Plesk, DirectAdmin, Hostinger) or a VPS, with no SSH needed
- Full source code
- WhatsApp Cloud API notifications: OTP, booking confirmations, reminders, payments, cancellations
- 5 payment gateways: Stripe, PayPal, Razorpay, PayU, Flutterwave
- Multi-vendor marketplace with commissions, wallet, tips, tax and subscriptions
- Modular: switch modules on or off per installation
- Multi-language

## Who it is for

- **Clinics and small hospital groups** that want appointment booking, doctor scheduling and patient records in one system.
- **Healthcare marketplace operators** where independent clinics, doctors, labs, therapists and home-care providers list on one platform and the operator earns commission on bookings.

## Modules

| Group | Modules |
|---|---|
| Clinical operations | Clinic, Doctor, Appointment, QuickBooking, Clinic Hours, Vital, Service, Specialization/Category |
| People | Customer (patient), Employee, User, Session |
| Marketplace | MultiVendor, Commission, Earning, Wallet, Tip, Tax, Currency, Subscriptions |
| Service delivery | Request Service, Home Services, Logistic |
| Site & content | Frontend, Menu Builder, Page, Blog, FAQ, Slider, Promotion, Tag, Location |
| Configuration | Custom Field, Custom Form, Notification Template, Language |

## Screenshots

![Multi-provider healthcare marketplace](https://www.darwinbark.com/assets/uploads/media-uploader/clinixo-multi-provider-healthcare-marketplace.jpg)
![Patient appointment booking flow](https://www.darwinbark.com/assets/uploads/media-uploader/clinixo-patient-appointment-booking-flow.jpg)
![Admin panel dashboard](https://www.darwinbark.com/assets/uploads/media-uploader/clinixo-admin-panel-dashboard.jpg)
![Payments, wallet and commissions](https://www.darwinbark.com/assets/uploads/media-uploader/clinixo-payments-wallet-commissions.jpg)
![WhatsApp Business notifications](https://www.darwinbark.com/assets/uploads/media-uploader/clinixo-whatsapp-business-notifications.jpg)

## Installation

See [docs/INSTALLATION.md](docs/INSTALLATION.md).

## Security work in 1.0.0

- Atomic, row-locked wallet updates (booking payment, refunds, commission debits, recharges)
- Rate-limited login, password reset and registration OTP endpoints
- HTML-escaped placeholders in notification email templates
- WhatsApp webhook verifies Meta's `X-Hub-Signature-256` signature

## Get Clinixo

Live demo: https://clinixo.darwinbark.com
Licence, pricing and quote: https://www.darwinbark.com/clinixo
Need custom healthcare software instead? https://www.darwinbark.com/healthcare-software-development

Built by [Darwinbark Technologies](https://www.darwinbark.com).
