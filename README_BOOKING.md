# Ticket Booking System

A full-stack booking system with concurrency handling, real-time seat polling, and booking expiry logic.

## Features

- **Admin Dashboard**: Create shows/trips with name, start time, and seat count
- **Live Seat Availability**: Real-time polling (5s intervals) with toast notifications
- **Atomic Booking**: Mutex-based locking prevents overbooking in high-concurrency scenarios
- **Booking Status Tracking**: PENDING → CONFIRMED or FAILED states
- **Auto Expiry**: Bookings in PENDING state for >2 minutes auto-expire to FAILED
- **Purple Theme**: Tailwind CSS with purple accents and gradients

## Architecture

### Backend (Express.js)

**Endpoints:**
- `GET /shows` – list all shows with available seat count
- `POST /shows` – create a new show (name, startTime, totalSeats)
- `GET /shows/:id/seats` – get seat layout and status for a show
- `POST /shows/:id/book` – atomically book seats, returns bookingId & status
- `GET /bookings/:id` – check booking status (useful for expiry polling)

**Concurrency:**
- Per-show mutex (FIFO queue) ensures atomic seat state transitions
- 100ms processing latency simulates real-world delays
- Booking expiry check runs every 10s

### Frontend (React + Vite)

**Pages:**
1. **ShowsList** – browse available shows, display seat count & availability
2. **Admin** – create shows with form validation, display all shows
3. **Booking** – select seats, confirm booking with live polling (5s), toggle polling on/off, show booking status

**Live Polling:**
- AbortController cancels in-flight requests on unmount
- Request-ID deduplication ignores stale responses
- Change detection shows "Seat availability updated" toast
- Console logs track polling lifecycle

## Setup

### Install dependencies
```powershell
npm install
```

### Run backend server
```powershell
npm run start:server
# Server listens on http://localhost:4000
```

### Run frontend (in another terminal)
```powershell
npm run dev
# Frontend at http://localhost:5173
```

### Test concurrency
```powershell
npm run simulate
# Fires 20 concurrent booking requests for same seat; shows success/conflict counts
```

## Workflow

1. Go to `/admin` → create a show with name, start time, and seat count (e.g., 40)
2. Go to `/` (Shows) → see the show listed with available seat count
3. Click "Book Now" → select seats, toggle "Live updates: ON/OFF", click "Confirm Booking"
4. Watch console for polling logs: `[poll] fetching seats, reqId=...`, `[poll] seat status changed`
5. View booking status: PENDING (immediate), then CONFIRMED or FAILED after server processes
6. Booking expires if left in PENDING for >2 minutes (auto-marked FAILED by server)

## Testing Concurrency

**Manual test:**
1. Create a show with 1 seat (e.g., "A1")
2. Open the booking page in 2 browser windows (same show)
3. In both windows, select "A1" and click "Confirm Booking" at nearly the same time
4. Expected: one succeeds (CONFIRMED), one fails (FAILED) due to server-side locking

**Automated test:**
```powershell
npm run simulate
# Output example:
# { success: 1, conflict: 19, other: 0, total: 20 }
# (Only 1 request can succeed for the same seat; 19 conflict)
```

## Concurrency Handling Strategy

The system uses a **mutex (mutual exclusion) lock** per show:
- When a booking request arrives, it acquires the lock
- While locked, it checks seat availability atomically
- If all seats available, marks them BOOKED
- Releases the lock
- Other waiting requests proceed in FIFO order

This ensures **no race conditions** and **no overbooking**, even under high concurrency.

## Booking Status Flow

```
Client submits booking
       ↓
Server creates Booking (status: PENDING, expiresAt: now + 120s)
       ↓
Acquires per-show mutex lock
       ↓
Checks availability + marks BOOKED
       ↓
Sets status: CONFIRMED
       ↓
Returns to client
       ↓
If not picked up within 2 min, server auto-marks: FAILED
```

## Files

- `server/index.js` – Express backend with mutex, booking storage, expiry check
- `server/simulate.js` – Concurrent booking stress test
- `src/pages/Admin.tsx` – Show creation form
- `src/pages/ShowsList.tsx` – Show browser with availability
- `src/pages/Booking.tsx` – Seat selection & booking with live polling
- `src/services/api.ts` – Fetch wrapper with AbortSignal support
- `src/index.css` – Purple theme CSS variables
- `package.json` – Scripts and dependencies

## Future Enhancements

- Persist data to SQLite/Postgres with row-level locking
- Floating toast component for better UX
- Optimistic locking (version fields) as alternative to mutexes
- Admin: cancel/refund bookings
- User: view booking history
- Payment integration
- SMS/email notifications
