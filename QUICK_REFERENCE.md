# Quick Reference - Ticket Booking System

## 🚀 Start Development (Copy-Paste Ready)

### Terminal 1: Frontend
```bash
cd c:\Users\kichu\Documents\codex
npm run dev
```

### Terminal 2: Backend  
```bash
cd c:\Users\kichu\Documents\codex
npm run start:server
```

### Test URLs
- Frontend: http://localhost:5174
- Backend: http://localhost:4000
- API: http://localhost:4000/shows (test GET)

---

## 📋 Admin Workflow

1. Visit: http://localhost:5174/admin
2. Fill form:
   - Name: "Express Mumbai Route" (3-100 chars)
   - Start: Tomorrow at 3 PM (must be future)
   - Seats: 100 (1-1000)
3. Click: "Create Show"
4. See: ✓ Success toast

**Error Examples**:
- Name too short: "AB" → ❌ "Name must be 3–100 characters"
- Date in past: Yesterday → ❌ "Start time must be in the future"
- Seats invalid: 2000 → ❌ "Total seats must be between 1 and 1000"

---

## 🎫 User Booking Workflow

1. Home: http://localhost:5174 (shows all available shows)
2. Search: Type "Mumbai" to filter
3. Sort: "Most Available" to see shows with free seats first
4. Select show: Click "Select & Book"
5. Pick seats: Click 5 seats to toggle selection
6. Confirm: Click "Confirm Booking"
7. Wait: Status shows "⏳ PENDING" with countdown
8. Result: "✓ CONFIRMED" or "❌ FAILED" in 1-2 seconds

---

## 🔄 Live Polling Test (2 Tabs)

1. **Tab 1**: Book a show (select 3 seats, confirm)
2. **Tab 2**: See toast "Seat availability updated" within 5 seconds
3. Toggle: Switch "Live Updates: OFF" to pause polling

---

## 📊 Stress Test (Single Command)

```bash
npm run simulate
```

Output:
```json
{ "success": 1, "conflict": 19, "other": 0, "total": 20 }
```

**Explanation**: 20 concurrent requests, only 1 succeeds (prevents overbooking).

---

## 📚 Documentation

| Document | Purpose | Length |
|----------|---------|--------|
| **FRONTEND_GUIDE.md** | Complete frontend reference | 500+ lines |
| **README_BOOKING.md** | Backend API & setup | 300+ lines |
| **SCALING_ARCHITECTURE.md** | Production deployment | 600+ lines |
| **SESSION_SUMMARY.md** | This session's work | 400+ lines |
| **README.md** | Master navigation | 200+ lines |

---

## 🛠️ npm Scripts

```bash
npm run dev                 # Start Vite dev server
npm run build              # Build production bundle
npm run preview            # Preview production build
npm run start:server       # Start Express backend
npm run simulate           # Run concurrency stress test
```

---

## 🎨 Styling Tips

**Purple Theme**: HSL 270° 60% 47%
```css
/* Use in classes */
text-primary              /* Purple text */
bg-primary               /* Purple background */
border-primary           /* Purple border */
focus:ring-primary       /* Purple focus ring */
```

**Responsive Breakpoints**:
```tsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
  {/* Mobile: 1 col, Tablet 768px+: 2 cols, Desktop 1024px+: 3 cols */}
</div>
```

---

## ❓ Troubleshooting (Quick Fixes)

| Issue | Fix |
|-------|-----|
| **Port 5173 in use** | Let Vite auto-select (→5174, 5175...) |
| **Can't reach /api/shows** | Start backend: `npm run start:server` |
| **Form won't validate** | Check constraints in FRONTEND_GUIDE.md |
| **Polling not updating** | Toggle "Live Updates: ON" |
| **"React is not defined"** | Not an error - modern JSX works without import |

---

## 🔐 Form Validation Rules

| Field | Rules |
|-------|-------|
| Name | 3–100 characters, non-empty |
| Start Time | Must be in the future (> now) |
| Total Seats | Integer 1–1000 |

---

## 📊 API Endpoints (Quick Reference)

```bash
# Get all shows
GET http://localhost:4000/shows

# Create a show
POST http://localhost:4000/shows
{ "name": "Show Name", "startTime": "2024-12-25T15:30:00Z", "totalSeats": 100 }

# Get seats for show
GET http://localhost:4000/shows/:id/seats

# Book seats
POST http://localhost:4000/shows/:id/book
{ "seatIds": ["A1", "A2", "A3"] }

# Check booking status
GET http://localhost:4000/bookings/:id
```

---

## 🎯 Key Features at a Glance

### Admin ✅
- Form validation (inline errors)
- Success confirmation (toast)
- Auto-generated seat layout

### User ✅
- Search/filter/sort shows
- Live polling (5-second updates)
- Atomic bookings (no overbooking)
- Real-time status (PENDING/CONFIRMED/FAILED)
- Expiry countdown (2 minutes)

### Technical ✅
- TypeScript strict mode
- React Context for state
- AbortController for safety
- Purple-first responsive design
- 1000+ lines of documentation

---

## 💡 Pro Tips

1. **Disable polling when scrolling**: Toggle "Live Updates: OFF" to improve performance
2. **Estimate price**: Selected seats × ₹250 = total cost
3. **Check backend logs**: Watch terminal 2 for booking details
4. **Test race conditions**: Run `npm run simulate` while user is booking
5. **Try mobile view**: F12 → Toggle device toolbar (responsive design test)

---

## 📞 Get Help

1. **Frontend issues**: See [FRONTEND_GUIDE.md → Troubleshooting](./FRONTEND_GUIDE.md#-troubleshooting)
2. **Backend issues**: See [README_BOOKING.md](./README_BOOKING.md)
3. **Production setup**: See [SCALING_ARCHITECTURE.md](./SCALING_ARCHITECTURE.md)
4. **This session**: See [SESSION_SUMMARY.md](./SESSION_SUMMARY.md)

---

**Last Updated**: December 2024  
**Status**: ✅ Production Ready  
**Version**: 1.0
