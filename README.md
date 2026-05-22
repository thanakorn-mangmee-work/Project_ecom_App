# GTXShop — Project_ecom_App

Full-stack E-Commerce marketplace: React Native (Expo) mobile app, NestJS API, and Python AI visual search service.

## Repository structure

| Folder | Stack | Description |
|--------|--------|-------------|
| `GTXShopApp/` | React Native · Expo · TypeScript | Mobile app (customer, seller, admin, courier) |
| `Backend/` | NestJS 11 · TypeORM · MySQL | REST API + WebSocket |
| `AI_Service/` | Python · FastAPI | Visual product search (MobileNetV3) |
| `sql/` | SQL | Schema and migrations |

## Quick start

See `วิธี Run.md` for run instructions (Thai).

### Backend

```bash
cd Backend
npm install
# copy .env.example → .env and configure MySQL, JWT, Cloudinary
npm run start:dev
```

### Mobile app

```bash
cd GTXShopApp
npm install
npx expo start
```

### AI service

```bash
cd AI_Service
pip install -r requirements.txt
python main.py
```

## Features

- Multi-role: customer, seller, admin, courier
- Cart, checkout, PromptPay / bank transfer / Stripe
- Flash Sale, coupons, wallet & withdrawals
- Real-time chat (Socket.io)
- AI visual search & Gemini product assistant
- Order tracking, returns/refunds, push notifications
- Thai / English (i18n)

## Documentation

- `สรุปโปรเจค.md` — full project summary (Thai)
- `โครงสร้างไฟล์หลัก.md` — file structure
- `Backend/README.md` — API setup

## License

Private / portfolio project.
