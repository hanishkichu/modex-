# System Architecture Diagrams

## 1. User Workflows

### Admin Creates a Show
```
┌─────────────────────────────────────────────────────────┐
│                    ADMIN WORKFLOW                       │
└─────────────────────────────────────────────────────────┘

  1. Navigate to /admin
       ↓
  2. Fill Form
     ├─ Name: "Mumbai Express" (3-100 chars)
     ├─ Start: 2024-12-25 15:30 (future date)
     └─ Seats: 100 (1-1000)
       ↓
  3. Real-time Validation
     ├─ Error if name < 3 chars → Clear on fix
     ├─ Error if date is past → Clear on fix
     └─ Error if seats out of range → Clear on fix
       ↓
  4. Click "Create Show"
       ↓
  5. Loading State (1-2 seconds)
       ↓
  6. Success Toast: "✓ Show 'Mumbai Express' created"
       ↓
  7. Form Clears & Resets
       ↓
  8. Show Appears in ShowsList Instantly
```

### User Books Seats
```
┌─────────────────────────────────────────────────────────┐
│                   USER BOOKING WORKFLOW                 │
└─────────────────────────────────────────────────────────┘

  1. Browse Shows (/ page)
     ├─ See all shows
     ├─ Search: "Mumbai" filters results
     ├─ Sort: By time or availability
     └─ Status: "✓ Available", "⚠ Limited", "❌ Sold Out"
       ↓
  2. Select a Show
     └─ Click "Select & Book"
       ↓
  3. View Seat Grid
     ├─ 🟪 Light purple = Available (clickable)
     └─ 🟫 Dark purple = Booked (disabled)
       ↓
  4. Select Seats (Multiple)
     ├─ Click A1 → Ring highlights
     ├─ Click A2 → Ring highlights
     ├─ Click A3 → Ring highlights
     └─ Right panel shows: Selected: [A1, A2, A3], Est. Price: ₹750
       ↓
  5. Click "Confirm Booking"
       ↓
  6. Backend Atomically Reserves Seats
     └─ FIFO Mutex locks per-show resource
       ↓
  7. Status: "⏳ PENDING" (with countdown)
     └─ Timer: 120s → 119s → 118s ...
       ↓
  8. After 1-2 seconds: Status → "✓ CONFIRMED"
     └─ Or after ~100ms: Status → "❌ FAILED" (race condition)
       ↓
  9. On Success
     ├─ Booking ID: "abc-123-def-456"
     ├─ Confirm button disabled
     ├─ Can share ID with customer
     └─ Seats refresh to show bookings
```

---

## 2. Real-Time Polling

### 5-Second Polling Loop
```
┌────────────────────────────────────────────────────────────────┐
│                    POLLING MECHANISM                           │
└────────────────────────────────────────────────────────────────┘

User on Booking Page:
  ↓
[Live Updates Toggle: ON] 🔴
  ↓
Immediate First Fetch (no delay)
  ├─ GET /shows/:id/seats
  └─ Compare: Old A1=available, New A1=booked → Change detected!
       ↓
       Show Toast: "Seat availability updated"
  ↓
[5 seconds later...]
  ├─ Fetch again
  └─ No change detected → Silent (no toast)
  ↓
[5 seconds later...]
  ├─ Fetch again
  └─ Change detected → Toast again
  ↓
[Repeat every 5 seconds]
  ↓
User Navigates Away or Toggles OFF 🔴 → 🔪
  ├─ AbortController cancels in-flight request
  ├─ Interval cleared
  └─ No memory leaks
```

---

## 3. Backend Concurrency Control

### Per-Show FIFO Mutex
```
┌────────────────────────────────────────────────────────────────┐
│              ATOMIC BOOKING (Race Condition Prevention)        │
└────────────────────────────────────────────────────────────────┘

Show "Mumbai Express" (20 total seats, all available)

Scenario: 20 users book at the EXACT same millisecond

  Timeline:
  ┌──────────────────────────────────────────┐
  │ t=0ms: 20 Concurrent Booking Requests   │
  │   ├─ Request A: Book seat A1            │
  │   ├─ Request B: Book seat A1            │
  │   ├─ Request C: Book seat A1            │
  │   ├─ ... (17 more)                      │
  │   └─ Request T: Book seat A1            │
  └──────────────────────────────────────────┘
         ↓
         [FIFO Mutex Lock for Show]
         ↓
  ┌──────────────────────────────────────────┐
  │ t=1ms: Request A acquires lock           │
  │ ├─ Check: A1 available? YES              │
  │ ├─ Reserve: A1 → booked                  │
  │ └─ Release lock                          │
  └──────────────────────────────────────────┘
         ↓
  ┌──────────────────────────────────────────┐
  │ t=2ms: Request B acquires lock           │
  │ ├─ Check: A1 available? NO (booked)      │
  │ └─ Fail: Return conflict error           │
  └──────────────────────────────────────────┘
         ↓
  ┌──────────────────────────────────────────┐
  │ t=3-21ms: Requests C-T process same way  │
  │ ├─ Each waits for lock                   │
  │ ├─ Check seat status                     │
  │ ├─ Fail (already booked)                 │
  │ └─ Release lock                          │
  └──────────────────────────────────────────┘
         ↓
  Results:
  ├─ Success: 1 (Request A)
  ├─ Conflicts: 19 (Requests B-T)
  └─ Overbooking: 0 (PREVENTED!)
```

### Booking Lifecycle
```
Frontend → Backend

POST /shows/:id/book
  ↓
[Backend]
  ├─ Lock per-show FIFO mutex
  │   ├─ Check each seat available?
  │   ├─ Atomically mark as booked
  │   └─ Create booking record with PENDING status
  ├─ Release lock
  └─ Return immediately: { status: "PENDING", bookingId: "abc..." }
  ↓
[Background: Expiry Checker]
  ├─ Every 10 seconds, scan bookings
  ├─ If PENDING > 2 minutes old → mark FAILED
  └─ If PENDING < 2 minutes → leave as is
  ↓
[Frontend Polling]
  ├─ Every 5 seconds: GET /bookings/:id
  └─ If status changed → Update display
       Status Flow: PENDING → CONFIRMED (or FAILED)
```

---

## 4. Data Flow

### Frontend → Backend → Database (Future)
```
┌──────────────────────────────────────────────────────────────┐
│                        COMPONENT LAYER                       │
├──────────────────────────────────────────────────────────────┤
│  Admin.tsx         ShowsList.tsx         Booking.tsx         │
│  (Form)            (Browse)              (Select & Book)     │
└────────┬──────────────┬─────────────────────┬────────────────┘
         │ useState     │ useState            │ useState
         ↓             ↓                     ↓
┌──────────────────────────────────────────────────────────────┐
│                    CONTEXT LAYER (State)                     │
├──────────────────────────────────────────────────────────────┤
│  ShowsContext.tsx (useShows hook)                            │
│  ├─ shows: Show[]                                            │
│ ├─ loading: boolean                                          │
│  ├─ error: string                                            │
│  └─ refresh(): Promise<void>                                 │
└────────┬────────────────────────────────────────────────────┘
         │ calls
         ↓
┌──────────────────────────────────────────────────────────────┐
│                  API CLIENT LAYER (services/api.ts)         │
├──────────────────────────────────────────────────────────────┤
│ fetchShows()              GET /shows                          │
│ createShow(data)          POST /shows                         │
│ fetchSeats(showId)        GET /shows/:id/seats               │
│ fetchSeatsWithSignal()    GET /shows/:id/seats (with signal) │
│ bookSeats(showId, ids)    POST /shows/:id/book               │
└────────┬─────────────────────────────────────────────────────┘
         │ fetch()
         ↓
┌──────────────────────────────────────────────────────────────┐
│             BACKEND LAYER (Express @ :4000)                  │
├──────────────────────────────────────────────────────────────┤
│ GET /shows              → Return all shows                    │
│ POST /shows             → Create show, generate seats         │
│ GET /shows/:id/seats    → Return seat status array            │
│ POST /shows/:id/book    → Atomic booking with FIFO mutex      │
│ GET /bookings/:id       → Return booking status               │
└────────┬────────────────────────────────────────────────────┘
         │ in-memory
         ↓
┌──────────────────────────────────────────────────────────────┐
│            DATA STORE (In-Memory, PostgreSQL in Prod)        │
├──────────────────────────────────────────────────────────────┤
│ shows: Map<showId, Show>                                      │
│ seats: Map<showId, Seat[]>                                    │
│ bookings: Map<bookingId, Booking>                             │
│ locks: Map<showId, FIFO Mutex>                                │
└──────────────────────────────────────────────────────────────┘
```

---

## 5. Production Scale (Future)

### Current (Monolithic)
```
┌──────────────┐
│ React App    │
│ (Vite)       │
└──────┬───────┘
       │
   http://localhost:5174
       │
       ↓
┌──────────────────┐
│ Express Server   │
│ (In-Memory)      │
│ (Single Process) │
└──────┬───────────┘
       │
       ↓
    Shows, Seats, Bookings
    (Lost on restart)
```

### Future Production (Scalable)
```
┌───────────────────────────────────────────────────────────────┐
│                        LOAD BALANCER                          │
│                      (Nginx/HAProxy)                          │
└────────────┬────────────────────┬────────────────┬────────────┘
             │                    │                │
      ┌──────▼──┐         ┌──────▼──┐      ┌──────▼──┐
      │API Pod 1│         │API Pod 2│  ... │API Pod N│
      │Express  │         │Express  │      │Express  │
      └──────┬──┘         └──────┬──┘      └──────┬──┘
             │                  │                │
             └──────────┬───────┴────────┬───────┘
                        │                │
          ┌─────────────▼─────────────────▼────────────┐
          │      PostgreSQL Sharding                   │
          ├─────────────────────────────────────────────┤
          │ Shard 1   │ Shard 2   │ ... │ Shard N       │
          │ (user    │ (user     │     │ (user N%)     │
          │  0-20%)  │  20-40%)  │     │              │
          │ + Replica│ + Replica │     │ + Replica     │
          └─────────────────────────────────────────────┘
                    ↓
          ┌──────────────────────┐
          │   Redis Cache        │
          │ (Seat availability)  │
          │ (Show metadata)      │
          └──────────────────────┘
                    ↓
          ┌──────────────────────┐
          │ RabbitMQ / Kafka     │
          │ (booking.created)    │
          │ (booking.confirmed)  │
          │ (booking.expired)    │
          └──────────────────────┘
                    ↓
          ┌──────────────────────┐
          │  Worker Processes    │
          │ • Payment processing │
          │ • Email notifications│
          │ • Analytics          │
          └──────────────────────┘
```

---

## 6. Deployment Architecture

### Development (Current)
```
Terminal 1:              Terminal 2:
npm run dev         npm run start:server
    ↓                   ↓
Vite Server         Express Server
:5174               :4000
    ↓                   ↓
http://localhost:5174  http://localhost:4000
```

### Production (Kubernetes)
```
┌────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                  │
├────────────────────────────────────────────────────────┤
│                                                        │
│  ┌─────────────────────────────────────────┐          │
│  │         Nginx Ingress Controller        │          │
│  │  (example.com → API/Frontend)           │          │
│  └────────────────┬────────────────────────┘          │
│                   │                                    │
│     ┌─────────────┴──────────────┐                    │
│     ↓                            ↓                    │
│  ┌────────────────┐      ┌──────────────────┐        │
│  │ Frontend Pod   │      │  API Pods (10-100)       │
│  │ (React build)  │      │ (Horizontal Scale)       │
│  │ Static HTML/JS │      │ HPA: CPU/Memory          │
│  └────────────────┘      └────────┬─────────┘        │
│                                  │                   │
│                                  ↓                   │
│                    ┌──────────────────────┐          │
│                    │  CloudSQL / RDS      │          │
│                    │  PostgreSQL Replicas │          │
│                    │  + Read Replicas     │          │
│                    └──────────────────────┘          │
│                                                       │
└────────────────────────────────────────────────────────┘
```

---

## 7. Form Validation State Machine

### Admin Form States
```
                    ┌─────────────────────┐
                    │    IDLE / READY     │
                    │  (No form errors)   │
                    └──────────┬──────────┘
                               │
         User fills form → Validation runs
         (on blur or change)    │
                               ↓
                    ┌─────────────────────┐
                    │  HAS ERRORS         │
                    │  (Red text below    │
                    │   input fields)     │
                    └──────────┬──────────┘
                               │
              User corrects → Error clears
              (on change)      │
                               ↓
                    ┌─────────────────────┐
                    │  VALIDATING         │
                    │  (Button disabled)  │
                    └──────────┬──────────┘
                               │
           Form submitted    │
           Validating...       ↓
                    ┌─────────────────────┐
                    │  LOADING            │
                    │  (Spinner on btn)   │
                    │  (API call)         │
                    └──────────┬──────────┘
                               │
                    ┌──────────┴──────────┐
                    ↓                     ↓
        ┌─────────────────────┐ ┌──────────────────┐
        │  ERROR              │ │  SUCCESS         │
        │  (Red banner)       │ │  (Green toast)   │
        │  (Form kept)        │ │  (Form cleared)  │
        │  (Retry button)     │ │  (Back to IDLE)  │
        └─────────────────────┘ └──────────────────┘
```

---

## 8. Component Hierarchy

### Page Structure
```
App
├── Header (Navigation)
│   ├─ "Ticket Booking" Title
│   ├─ Link: Shows
│   └─ Link: Admin
│
├── Routes
│   ├─ / → ShowsList
│   │   ├─ Search & Filter Input
│   │   ├─ Sort Dropdown
│   │   └─ Shows Grid
│   │       └─ ShowCard (x N)
│   │           ├─ Name, Time, Seats
│   │           ├─ Status Badge
│   │           └─ "Book Now" Button
│   │
│   ├─ /admin → AdminPage
│   │   ├─ Form
│   │   │   ├─ Name Input (with validation)
│   │   │   ├─ Start Time Picker (with validation)
│   │   │   ├─ Total Seats Input (with validation)
│   │   │   └─ Submit Button
│   │   ├─ Success Toast
│   │   └─ Created Shows List
│   │
│   └─ /booking/:id → BookingPage
│       ├─ Header (Show name, counts)
│       ├─ Live Updates Toggle
│       ├─ Toast Notifications
│       ├─ SeatGrid
│       │   └─ Seat Buttons (x N)
│       │       ├─ Available (Light)
│       │       ├─ Booked (Dark)
│       │       └─ Selected (Ring)
│       ├─ Selected Seats Summary
│       ├─ Booking Status Card
│       │   ├─ Status (PENDING/CONFIRMED/FAILED)
│       │   ├─ Booking ID
│       │   └─ Countdown Timer
│       └─ Confirm Button
│
└── Context Providers
    ├─ AuthProvider
    └─ ShowsProvider (useShows hook)
```

---

## 9. Error Handling Flow

### User Encounters Error
```
┌──────────────────────────────────────┐
│         User Action                  │
├──────────────────────────────────────┤
│ • Invalid form input                 │
│ • Network error (API unreachable)    │
│ • Race condition (seat already taken)│
│ • Booking expiry (2+ minutes)        │
│ • Server error (5xx)                 │
└───────────┬──────────────────────────┘
            │
            ↓
    ┌──────────────────────┐
    │  Catch Error         │
    │  setError(message)   │
    └──────────┬───────────┘
               │
    ┌──────────┴─────────────────┐
    ↓                            ↓
┌─────────────────┐  ┌──────────────────────┐
│ Form Validation │  │ API/Async Error      │
│ (Inline)        │  │ (Banner Component)   │
│                 │  │ (Red background)     │
│ Red text below  │  │ (Auto-dismiss or    │
│ each field      │  │  close button)       │
│ (red border)    │  │                      │
└─────────────────┘  └──────────────────────┘
│
│ (User sees exactly WHERE it failed)
│ (Can easily fix and retry)
```

---

**These diagrams help visualize:**
1. ✅ User workflows (admin & booking)
2. ✅ Real-time polling mechanics
3. ✅ Concurrency control (mutex)
4. ✅ Data flow (frontend → backend)
5. ✅ Scalability roadmap
6. ✅ Kubernetes deployment
7. ✅ Form validation state machine
8. ✅ Component hierarchy
9. ✅ Error handling

**Reference these while reading the code or documentation.**
