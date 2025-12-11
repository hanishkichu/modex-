# Ticket Booking System - Frontend & Backend

Complete full-stack ticket booking application with atomic seat reservation, live polling, and production-grade architecture.

## 📁 Project Structure

```
codex/
├── src/                          # React frontend (TypeScript + Tailwind)
│   ├── pages/                    # Admin, ShowsList, Booking pages
│   ├── components/               # ErrorBanner, SeatGrid
│   ├── contexts/                 # AuthContext, ShowsContext (state mgmt)
│   ├── services/                 # API client with AbortController
│   └── App.tsx                   # Main routing
├── server/                       # Express.js backend
│   ├── index.js                  # Atomic booking engine with FIFO mutex
│   └── simulate.js               # Concurrency stress test
├── FRONTEND_GUIDE.md             # Complete frontend documentation ✨ NEW
├── README_BOOKING.md             # Backend API reference & setup
├── SCALING_ARCHITECTURE.md       # Production deployment guide
└── package.json                  # Dependencies & npm scripts
```

## 🚀 Quick Start

### Prerequisites
- Node.js 16+
- npm 8+

### Installation

```bash
npm install
```

### Start Both Servers (Two Terminals)

**Terminal 1: Frontend (Vite)**
```bash
npm run dev
# → http://localhost:5174
```

**Terminal 2: Backend (Express)**
```bash
npm run start:server
# → http://localhost:4000
```

### Test the System

1. Open [http://localhost:5174](http://localhost:5174)
2. Go to Admin → Create a show
3. Return to Shows list → Select your show → Book seats
4. Watch live polling update seat availability in real-time

---

## 📖 Documentation

### For Frontend Developers
👉 **[FRONTEND_GUIDE.md](./FRONTEND_GUIDE.md)** ← START HERE
- Component reference (Admin, ShowsList, Booking)
- Form validation rules
- Live polling system explained
- Styling & theme customization
- Troubleshooting guide
- Usage workflows with examples

### For Backend Developers
👉 **[README_BOOKING.md](./README_BOOKING.md)**
- API endpoints (GET /shows, POST /shows/:id/book, etc.)
- Concurrency handling (FIFO mutex)
- Booking expiry logic (2-minute auto-fail)
- Running the simulator

### For DevOps / Production
👉 **[SCALING_ARCHITECTURE.md](./SCALING_ARCHITECTURE.md)**
- Multi-tier architecture diagram
- PostgreSQL sharding strategy
- Redis caching layers
- Kubernetes deployment (HPA)
- Database replication & failover
- Message queue design (RabbitMQ/Kafka)

---

## ✨ Key Features

### Admin Dashboard
- ✅ Create shows with validation (name, date, seat count)
- ✅ Inline error messages
- ✅ Success toast notifications

### User Booking
- ✅ Browse shows with search/filter/sort
- ✅ Select seats interactively
- ✅ **Live polling** (5-second auto-refresh)
- ✅ Atomic bookings (no race conditions)
- ✅ Real-time status tracking (PENDING/CONFIRMED/FAILED)
- ✅ 2-minute expiry countdown

### Technical Highlights
- ✅ TypeScript for type safety
- ✅ AbortController for safe request cancellation
- ✅ Per-show FIFO mutex for concurrency
- ✅ Purple-themed responsive design
- ✅ React Context for state management
- ✅ Production scaling roadmap (PostgreSQL, Redis, Kafka)

---

## 🛠️ Available Scripts

```bash
npm run dev              # Start Vite dev server (frontend)
npm run build            # Build production assets
npm run preview          # Preview production build
npm run start:server     # Start Express backend
npm run simulate         # Run concurrency stress test
```

---

## 🏗️ Architecture

### Frontend → Backend Data Flow

```
Admin Form
    ↓
[React State] → [ShowsContext]
    ↓
[API Client] → fetchSeats() / bookSeats()
    ↓
[Backend] → Express @ :4000
    ↓
Atomic Booking Engine
(Per-show FIFO mutex)
```

### Booking Flow

```
1. Select Seats (local state, no API call)
2. Click Confirm → POST /shows/:id/book
3. Backend atomically reserves seats (mutex lock)
4. Return bookingId + status:PENDING
5. Frontend polls GET /bookings/:id every 5s
6. Status becomes CONFIRMED or FAILED
7. If not confirmed in 2min → auto-expires to FAILED
```

---

## 🎨 Styling

**Theme**: Purple-first design with HSL color system
- Primary: HSL 270° 60% 47%
- Responsive: Mobile-first, breakpoints at 768px & 1024px
- Dark mode ready (CSS variables)

---

## 🧪 Testing

### Manual Test Workflow

1. **Create a show**
   ```
   Admin → Name: "Test Show" → Start: Tomorrow 3 PM → Seats: 100 → Create
   ```

2. **Verify in ShowsList**
   ```
   Shows list should show new show with 100 available seats
   ```

3. **Book seats**
   ```
   Select Show → Click 5 seats (e.g., A1-A5) → Confirm Booking
   ```

4. **Watch polling**
   ```
   Toggle "Live Updates: ON"
   Open 2 browser tabs, book in Tab 1
   Tab 2 should show "Seat availability updated" toast in ~5s
   ```

5. **Stress test** (optional)
   ```bash
   npm run simulate
   # Fires 20 concurrent requests for same seat
   # 1 succeeds, 19 fail (prevents overbooking)
   ```

---

## 📋 Environment Variables

### Frontend (.env)
```
VITE_API_BASE=http://localhost:4000
```

### Backend (.env)
```
PORT=4000
CORS_ORIGIN=http://localhost:5174
```

---

## 🚨 Troubleshooting

### Port conflicts?
```bash
# Kill port 5173/5174 and 4000
lsof -i :5173 && lsof -i :4000  # macOS/Linux
# Then restart servers
```

### API returning 404?
```bash
# Ensure backend is running:
npm run start:server

# Check VITE_API_BASE in .env
VITE_API_BASE=http://localhost:4000
```

### Form validation not working?
```
See FRONTEND_GUIDE.md → Troubleshooting section
```

---

## 📚 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18.2, TypeScript 5, Vite 5, Tailwind CSS 3.4 |
| **Routing** | React Router 6.12 |
| **State** | React Context API |
| **Backend** | Express 4.18.2 (ES modules) |
| **Styling** | Tailwind CSS with HSL variables |
| **Build** | Vite 5 |

---

## 🎯 Next Steps

### Short Term
- [ ] Implement user authentication
- [ ] Add payment gateway
- [ ] Email confirmations

### Long Term
- [ ] PostgreSQL + Sharding
- [ ] Redis caching
- [ ] Kafka message queues
- [ ] Kubernetes deployment
- [ ] Mobile app (React Native)

---

## 📞 Support

For detailed guidance:
- **Frontend**: See [FRONTEND_GUIDE.md](./FRONTEND_GUIDE.md)
- **Backend**: See [README_BOOKING.md](./README_BOOKING.md)
- **Scaling**: See [SCALING_ARCHITECTURE.md](./SCALING_ARCHITECTURE.md)

---

**Status**: ✅ Production Ready  
**Version**: 1.0  
**Last Updated**: December 2024

