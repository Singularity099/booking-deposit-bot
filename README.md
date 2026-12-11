# Booking + Deposit Telegram Bot

A production-ready Telegram bot template for appointment businesses — salons, barbers, tutors, clinics, studios. Clients book a slot and pay a deposit without leaving the chat; admins manage everything inside Telegram.

**[Get the full source code →](https://www.getly.store/product/booking-deposit-telegram-bot-python-stars-getly)** ($39, self-hosted)

## How it works

```text
service → date → free slot → phone → deposit payment → confirmation + ICS → 24h reminder
```

- **Real availability** — slots calculated from your working hours by weekday, with a configurable booking horizon.
- **Deposit modes** — `manual` (admin confirms), Telegram Stars (`XTR`), or a Getly checkout link.
- **Admin panel** — `/admin`: today's bookings, pending approvals, services, hours, CSV export, stats.
- **Reminders** — automatic 24-hour reminder for confirmed bookings.
- **Calendar** — ICS file sent after confirmation.
- **RU/EN interface** — selected automatically from the client's Telegram `language_code`.
- **Optional Getly license gate** — buyers enter a `GETLY-...` key, validated against the public Getly license API.

## Tech stack

Python 3.10+, SQLite, Dockerfile, `.env.example`, tests.

## Quick start (after purchase)

```bash
pip install -r requirements.txt
cp .env.example .env   # set BOT_TOKEN and ADMIN_IDS
python main.py
```

Or with Docker:

```bash
docker build -t booking-bot .
docker run --env-file .env -v $(pwd)/data:/app/data booking-bot
```

## Payment notes

Stars payments require a `/paysupport` and `/terms` flow (included) and testing in Telegram's test environment. The Getly deposit mode needs an API key with `checkout:create` scope.

## License

Commercial use is allowed according to the [Getly listing license](https://www.getly.store/product/booking-deposit-telegram-bot-python-stars-getly) you purchase.

---

*This repository documents the product; the full source code is delivered as a ZIP with your purchase.*
