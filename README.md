# Cvestok — Flower Marketplace with AI Pricing & Split Payments

**Cvestok** is a full-featured flower marketplace platform that connects local florists with customers.  
Florists list surplus flowers (fresh leftovers from new shipments) at discounts up to 70%.  
Customers buy fresh flowers at half price, and the platform handles payments, delivery, and order tracking.

---

## 🚀 Key Features

### For Customers
- **Smart Catalog** — filter by flower type, price, discount (up to 70%)
- **AI-Powered Pricing** — neural network analyzes photos and suggests fair market price
- **Hot Deals** — “🔥 Hot Bouquet” label for discounts ≥50%
- **Fast Delivery** — Yandex.Delivery (15 min pickup → 30–60 min delivery)
- **SBP Payments** — QR code payments via Faster Payments System (0.7% fee)
- **Order Tracking** — real-time status updates

### For Florists (Sellers)
- **Multi-branch hierarchy** — IP (owner) manages multiple branches, each with own login
- **Easy listing** — upload photo → AI analysis → set price → publish
- **Promotion tools** — boost to top (100₽/3 days) or highlight color (300₽/3 days)
- **Split payments** — platform takes 14% commission, rest goes to florist automatically
- **Order notifications** — email + Telegram alerts

### Admin Features
- **Full control** — manage all IPs, branches, listings, orders, payouts
- **Moderation** — approve/reject listings with comments
- **Analytics** — sales reports, top sellers, financial overview

---

## 🛠 Tech Stack

| Layer | Technology |
|:---|:---|
| **Backend** | Python 3.12 + FastAPI |
| **Database** | PostgreSQL (SQLAlchemy ORM) |
| **Payment Gateway** | Your Payments (Alfa-Bank) – SBP, split payments |
| **Delivery API** | Yandex.Delivery API |
| **AI/ML** | DeepSeek API (flower recognition & price estimation) |
| **Frontend** | HTML/CSS/JS + responsive design |
| **Mobile App** | Android (Kotlin + Jetpack Compose) – coming soon |
| **Infrastructure** | Docker, Nginx, systemd, VPS (FirstVDS) |

---

## 💰 Payment & Split Logic

- Customer pays **bouquet price + delivery fee** (Yandex.Delivery + 100₽ markup)
- Platform commission: **14% of bouquet price**
- Florist receives: **bouquet price − 14% commission**
- Platform receives: **delivery fee + 14% commission**

**Example:**
- Bouquet: 1000₽
- Delivery (Yandex + 100): 400₽
- Total: 1400₽
- Florist gets: 860₽
- Platform gets: 540₽

---

## 📦 Installation

### Prerequisites
- Python 3.12+
- PostgreSQL 15+
- Docker (optional)
- Your Payments merchant account (sandbox)

### Backend Setup

```bash
# Clone repository
git clone https://github.com/yourusername/cvestok.git
cd cvestok/backend

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your keys (YPMN, DeepSeek, Yandex.Delivery)

# Initialize database
python -m app.init_db

# Run server
uvicorn app.main:app --host 0.0.0.0 --port 8000
Environment Variables
env
# Your Payments (split payments)
YPMN_MERCHANT_CODE=cvestoko
YPMN_SECRET_KEY=your_secret_key
YPMN_PAYMENT_METHOD=FASTER_PAYMENTS
YPMN_WEBHOOK_URL=https://cvestok.ru/api/payment/ypmn-webhook

# DeepSeek AI
DEEPSEEK_API_KEY=your_deepseek_key

# Yandex.Delivery
YANDEX_DELIVERY_API_KEY=your_yandex_key

# Database
DATABASE_URL=postgresql://user:password@localhost/cvestok
🔄 Split Payment Workflow
Customer places order → pays via SBP QR code

Your Payments creates payment with marketplace array (two recipients: platform + florist)

Webhook updates order status to paid

Yandex.Delivery API calculates delivery cost

Platform transfers florist's share automatically

Order goes to delivery → customer receives bouquet

📁 Project Structure
text
cvestok/
├── backend/
│   ├── app/
│   │   ├── api/           # REST endpoints
│   │   ├── services/      # YPMN, DeepSeek, Yandex.Delivery
│   │   ├── models/        # SQLAlchemy models
│   │   ├── schemas/       # Pydantic schemas
│   │   └── main.py        # FastAPI entry point
│   ├── static/            # HTML, CSS, images
│   └── .env.example
├── android/               # Kotlin app (coming soon)
├── docker-compose.yml
├── nginx.conf
└── README.md
🧪 Testing
Test Payment (Sandbox)
Use test card: 4111111111111111 (expiry 12/30, CVV 123)

SBP test: follow QR code → confirm in test banking app

API Endpoints
Method	Endpoint	Description
POST	/api/auth/register	Register user (buyer or florist)
POST	/api/auth/login	Login
GET	/api/listings	Get product catalog
POST	/api/orders	Create order with split payment
POST	/api/payment/ypmn-webhook	YPMN callback handler
📄 Legal
Offer Agreement — cvestok.ru/offer

Privacy Policy — cvestok.ru/privacy

Refund Policy — cvestok.ru/refund-policy

Delivery Terms — cvestok.ru/delivery

📞 Contact
Email: info@cvestok.ru

Telegram: @cvestok_support

GitHub: github.com/yourusername/cvestok

📝 License
© 2026 Cvestok. All rights reserved.

🙏 Acknowledgements
Your Payments — split payment processing

DeepSeek — AI flower recognition

Yandex.Delivery — logistics API

Alfa-Bank — acquiring & SBP
