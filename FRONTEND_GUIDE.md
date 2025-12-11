# Frontend Guide - Ticket Booking System

## Overview

This is a modern **React + TypeScript + Tailwind CSS** frontend for a high-concurrency ticket booking system. It provides two main views:
- **Admin Dashboard**: Create and manage shows/trips
- **User Booking Interface**: Browse shows and book seats

---

## 📋 Table of Contents

1. [Features](#features)
2. [Architecture](#architecture)
3. [Setup & Development](#setup--development)
4. [Usage Workflows](#usage-workflows)
5. [Component Reference](#component-reference)
6. [Form Validation Rules](#form-validation-rules)
7. [Live Polling System](#live-polling-system)
8. [Styling & Theme](#styling--theme)
9. [Troubleshooting](#troubleshooting)

---

## ✨ Features

### Admin Features
- ✅ **Show/Trip Creation**: Create shows with name, start time, and total seats
- ✅ **Real-time Validation**: Inline error messages with instant feedback
- ✅ **Success Confirmation**: Toast notification on successful creation
- ✅ **Dynamic Seat Layout**: Auto-generates seats (A1-A20, B1-B20, etc.) based on total seats

### User Features
- ✅ **Browse Shows**: See all available shows with seat availability
- ✅ **Search & Filter**: Search by show name and sort by time or availability
- ✅ **Live Seat Updates**: Real-time polling (5-second intervals) detects seat changes
- ✅ **Atomic Bookings**: Select multiple seats and confirm booking atomically
- ✅ **Booking Status Tracking**: Monitor PENDING/CONFIRMED/FAILED states
- ✅ **Expiry Countdown**: Visual timer shows remaining time for pending bookings (2 minutes)
- ✅ **Responsive Design**: Works on desktop, tablet, and mobile

---

## 🏗️ Architecture

### Project Structure

```
src/
├── pages/
│   ├── Admin.tsx          # Show/trip creation form with validation
│   ├── ShowsList.tsx      # Browse and filter available shows
│   └── Booking.tsx        # Seat selection and booking confirmation
├── components/
│   ├── ErrorBanner.tsx    # Error alert display (purple theme)
│   └── SeatGrid.tsx       # Interactive seat grid with selection UI
├── contexts/
│   ├── AuthContext.tsx    # Authentication context (stub for extensibility)
│   └── ShowsContext.tsx   # Shows state management + API integration
├── services/
│   └── api.ts             # API client with AbortController support
├── types.ts               # TypeScript interfaces
├── App.tsx                # Main routing and layout
├── main.tsx               # React entry point
└── index.css              # Global styles and purple theme variables
```

### Data Flow

```
┌─────────────────────┐
│   React Components  │
│  (Admin/Shows/Book) │
└──────────┬──────────┘
           │
           ↓
┌─────────────────────┐
│   ShowsContext      │  ← State management + API calls
│   useShows() hook   │
└──────────┬──────────┘
           │
           ↓
┌─────────────────────┐
│   api.ts (Client)   │  ← AbortController for safe cancellation
│   fetchShows()      │  ← fetchSeatsWithSignal() for polling
│   bookSeats()       │
└──────────┬──────────┘
           │
           ↓
┌─────────────────────┐
│  Backend @ :4000    │  ← Express server with atomic booking
└─────────────────────┘
```

### State Management

- **React Context API**: ShowsContext maintains shows list, loading, and error states
- **Local Component State**: Form state (name, startTime, totalSeats) in Admin component
- **Refs for Polling**: useRef to track AbortController, request IDs, mounted state (safe cleanup)

---

## 🚀 Setup & Development

### Prerequisites

```bash
Node.js 16+ 
npm 8+
```

### Installation

```bash
cd codex
npm install
```

### Start Development Servers

**Terminal 1: Frontend (Vite dev server)**
```bash
npm run dev
# Starts at http://localhost:5174 (or next available port)
```

**Terminal 2: Backend (Express server)**
```bash
npm run start:server
# Starts at http://localhost:4000
```

### Environment Variables

Frontend uses `VITE_API_BASE` env var (defaults to `http://localhost:4000`):

```bash
# .env
VITE_API_BASE=http://localhost:4000
```

### Build for Production

```bash
npm run build
```

Output: `dist/` folder (static assets only; API must point to backend)

---

## 📖 Usage Workflows

### Workflow 1: Admin Creates a New Show

1. **Navigate to Admin Panel**
   - Click `Admin` link in top navigation
   - URL: `http://localhost:5174/admin`

2. **Fill the Form**
   ```
   Show/Bus Name:     "Bangalore to Mumbai Express"
   Start Time:        "2024-12-25 15:30" (must be future)
   Total Seats:       "80"
   ```

3. **Validation Happens Automatically**
   - Name: 3–100 characters (red error if not met)
   - Start Time: must be in the future (red error if past)
   - Total Seats: 1–1000 (red error if out of range)
   - Errors clear when you fix the field

4. **Submit**
   - Click `Create Show`
   - Loading spinner shows (1-2 seconds)
   - ✓ Success toast appears: `"✓ Show 'Bangalore to Mumbai Express' created successfully"`
   - Form auto-clears
   - New show appears in ShowsList immediately

### Workflow 2: User Browses and Books Seats

1. **View Available Shows**
   - Default landing page: `http://localhost:5174/`
   - See grid of all shows with:
     - Show name
     - Start time
     - Total seats
     - Available seats (green badge)
     - Availability progress bar

2. **Search & Filter** (optional)
   - Search by name (e.g., "Mumbai" finds all Mumbai routes)
   - Sort by:
     - **Earliest First**: Shows starting soonest appear first
     - **Most Available**: Shows with most empty seats appear first
   - Click `🔄 Refresh Now` to manually update

3. **Select a Show**
   - Click `Select & Book` button
   - Navigates to booking page (e.g., `/booking/show-id-123`)

4. **Select Seats**
   - Visual seat grid appears
   - **Available seats**: Light purple background, clickable
   - **Booked seats**: Dark purple background, disabled
   - Click a seat to toggle selection (ring highlight added)
   - Selected seats shown in right panel with IDs and estimated price

5. **Real-time Polling** (optional)
   - `🔴 Live Updates: ON` (default enabled)
   - Every 5 seconds, frontend fetches seat status
   - If seats change (someone books), toast appears: `"Seat availability updated"`
   - Toggle to `⚪ OFF` to pause polling (useful if scrolling)

6. **Confirm Booking**
   - Click `Confirm Booking` button
   - Status changes to: `"⏳ Booking Status: PENDING"` with ID
   - Timer counts down from 120 seconds (2 minutes)
   - Backend reserves seats atomically (race condition handled)

7. **Wait for Confirmation**
   - **Best Case** (no conflicts): Status → `"✓ Booking Confirmed"` in 1-2 seconds
   - **Race Condition** (someone booked same seat): Status → `"❌ Booking Failed"` after ~100ms
   - Seats auto-refresh to show the conflict

8. **Success** ✓
   - Share Booking ID with customer: `"abc-123-def-456"`
   - Booking button disabled once confirmed
   - Can go back to shows and try booking other shows

---

## 🧩 Component Reference

### `Admin.tsx` (Show Creation Form)

**Props**: None (uses `useShows()` context)

**State**:
```typescript
name: string                          // Show/trip name
startTime: string                     // ISO format (datetime-local input)
totalSeats: string                    // Number as string (from <input>)
formErrors: Record<string, string>    // Validation errors per field
isSubmitting: boolean                 // Loading state during API call
successMsg: string                    // Success confirmation text
```

**Key Functions**:
- `validateForm()`: Checks name length, startTime future, totalSeats 1–1000
- `handleNameChange()`: Real-time validation with error clearing
- `onCreate()`: Form submission with async API call

**Example**:
```tsx
// Create a show
<input 
  value={name} 
  onChange={(e) => handleNameChange(e.target.value)}
  className={formErrors.name ? 'border-red-500' : ''}
/>
{formErrors.name && <p className="text-red-600 text-sm">{formErrors.name}</p>}
```

---

### `ShowsList.tsx` (Browse Shows)

**Props**: None (uses `useShows()` context)

**Features**:
- Auto-refresh every 30 seconds (via interval in useEffect)
- Search filters by name (case-insensitive)
- Sort by time or availability
- Availability progress bar
- Status badges: ✓ Available, ⚠ Limited, ❌ Sold Out
- Manual refresh button

**Example**:
```
Filter: "Mumbai" → Shows only Mumbai routes
Sort: "Most Available" → Shows with 50 seats free appear first
Auto-refresh: Every 30s, seat counts update
```

---

### `Booking.tsx` (Seat Selection & Booking)

**Props**: `:id` route param (showId)

**State**:
```typescript
seats: Array<{ id, status, _selected }>  // Seat data from backend
showInfo: Show                            // For header display
bookingStatus: 'PENDING' | 'CONFIRMED' | 'FAILED' | undefined
bookingId: string                         // UUID from backend
liveUpdates: boolean                      // Enable/disable polling
expiryTime: number                        // Milliseconds until expiry (2 min from now)
```

**Key Functions**:
- `doFetch()`: Polling every 5s with change detection (AbortController for cleanup)
- `confirm()`: Submit booking, set PENDING, wait for confirmation
- `getTimeRemaining()`: Calculate countdown seconds

**Polling Behavior**:
```typescript
// Polls every 5 seconds (if liveUpdates === true)
useEffect(() => {
  if (!liveUpdates) return;  // Skip if disabled
  
  const doFetch = async () => {
    const controller = new AbortController();
    const seats = await fetchSeatsWithSignal(id, controller.signal);
    // Detect changes, show toast
  };
  
  doFetch();  // Immediate first fetch
  setInterval(doFetch, 5000);  // Then every 5s
}, [id, liveUpdates]);
```

**Safety Features**:
- ✅ Aborts stale requests (requestId tracking)
- ✅ Checks `isMounted` before setState
- ✅ Cleans up intervals/controllers on unmount
- ✅ Deduplicates toast notifications

---

### `SeatGrid.tsx` (Interactive Seats)

**Props**:
```typescript
seats: Array<{ id, status, _selected }>
onToggleLocal: (seatId, selected) => void
```

**Seat Status**:
- `available`: Light purple, clickable
- `booked`: Dark purple with strikethrough, disabled

**Styling**:
```tsx
// Available seat
<button className="bg-purple-100 rounded p-2 cursor-pointer">A1</button>

// Selected (with ring)
<button className="ring-2 ring-primary">A1</button>

// Booked (disabled)
<button disabled className="bg-purple-900 opacity-50 line-through">A2</button>
```

---

### `ErrorBanner.tsx` (Error Display)

**Props**:
```typescript
message: string
```

**Styling**: Purple-themed alert (HSL 270 60%)

```tsx
<ErrorBanner message="Invalid start time: must be in the future" />
```

---

## ✅ Form Validation Rules

### Admin Form Validation

| Field | Rules | Error Message |
|-------|-------|---------------|
| **Name** | 3–100 characters, non-empty | `"Name must be 3–100 characters"` |
| **Start Time** | Must be future (> current time) | `"Start time must be in the future"` |
| **Total Seats** | Integer 1–1000 | `"Total seats must be between 1 and 1000"` |

**Validation Timing**:
- ✅ Real-time on blur (input loses focus)
- ✅ Real-time on change (automatically clear errors)
- ✅ On form submission (block if errors exist)

**Example Code**:
```typescript
function validateForm() {
  const errors: FormErrors = {};
  
  if (!name.trim() || name.length < 3 || name.length > 100) {
    errors.name = "Name must be 3–100 characters";
  }
  
  if (new Date(startTime) <= new Date()) {
    errors.startTime = "Start time must be in the future";
  }
  
  const seats = Number(totalSeats);
  if (isNaN(seats) || seats < 1 || seats > 1000) {
    errors.totalSeats = "Total seats must be between 1 and 1000";
  }
  
  return errors;
}
```

---

## 🔄 Live Polling System

### How It Works

**Polling Interval**: 5 seconds (configurable in `Booking.tsx`)

```typescript
const POLL_INTERVAL = 5000;  // ms

useEffect(() => {
  if (!liveUpdates) return;
  
  doFetch();  // Immediate first fetch
  const interval = setInterval(doFetch, POLL_INTERVAL);
  
  return () => clearInterval(interval);
}, [id, liveUpdates]);
```

### Change Detection

Compares seat statuses before and after fetch:

```typescript
// Old: A1=available, A2=booked
// New: A1=booked, A2=booked
// Change detected? YES → show toast
```

### Safe Cancellation

Uses `AbortController` to prevent:
- ❌ Memory leaks (pending requests after unmount)
- ❌ State updates on unmounted component
- ❌ Race conditions (stale response overwrites newer)

```typescript
const controller = new AbortController();
const signal = controller.signal;

// Later: abort if unmounting or fetching again
controller.abort();  // Triggers AbortError in fetch
```

### Request ID Deduplication

```typescript
const reqId = ++lastRequestId.current;  // Increment on each fetch

// In response handler:
if (reqId !== lastRequestId.current) {
  // Stale response, ignore
  return;
}
// Fresh response, process
```

---

## 🎨 Styling & Theme

### Purple Theme System

**CSS Variables** (defined in `src/index.css`):

```css
:root {
  --color-primary: 270 60% 47%;      /* Main purple */
  --color-secondary: 265 60% 55%;    /* Lighter purple */
  --color-accent: 280 65% 50%;       /* Accent purple */
}
```

### Utility Classes

```css
.app-hero        /* Gradient background for <main> */
.btn-primary     /* Primary button (purple) */
.link-accent     /* Accent link (purple underline) */
```

### Responsive Breakpoints

- **Mobile**: `< 768px` (single column)
- **Tablet**: `768px–1024px` (2 columns)
- **Desktop**: `> 1024px` (3+ columns)

**Grid Classes**:
```tsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {/* Mobile: 1 col, Tablet: 2 cols, Desktop: 3 cols */}
</div>
```

### Color Palette

| Usage | Color | Class |
|-------|-------|-------|
| Primary text | `text-primary` | HSL 270° |
| Secondary text | `text-gray-600` | Gray |
| Success | `bg-green-100`, `text-green-800` | Green |
| Error | `bg-red-100`, `text-red-800` | Red |
| Warning | `bg-yellow-100`, `text-yellow-800` | Yellow |
| Neutral | `bg-white`, `border-gray-200` | White/Gray |

---

## 🐛 Troubleshooting

### Frontend Issues

#### Q: Vite dev server won't start
```bash
# Port 5173 already in use? Let Vite auto-select
npm run dev
# Will use 5174, 5175, etc.
```

#### Q: "Cannot GET /api/shows" (404 error)
```bash
# Backend not running? Start it:
npm run start:server
# Should see: "Booking server listening on http://localhost:4000"
```

#### Q: Form validation always fails
```
✓ Check:
- Name: 3–100 chars (e.g., "Mumbai Express" is OK)
- Start Time: Must be future (today's date + 1 hour works)
- Total Seats: 1–1000 (e.g., "100" is OK, "1001" is NOT)
```

#### Q: Polling doesn't show live updates
```
✓ Check:
- Toggle: "🔴 Live Updates: ON"?
- Open 2 browser tabs, book in Tab 1
- Tab 2 should show toast in ~5 seconds
- Check console: [poll] fetching seats, reqId=N
```

#### Q: Booking shows FAILED status
```
✓ Reasons:
- Someone else booked the same seat milliseconds before
- Seat availability changed (refresh ShowsList first)
- Network error (check backend logs)

✓ Fix: Select different seats and try again
```

#### Q: Hot Module Reload (HMR) not working
```bash
# Restart Vite:
npm run dev
# Press 'R' in terminal to restart
```

#### Q: Seat grid doesn't respond to clicks
```
✓ Check:
- Seat status: "available" (not "booked")
- Browser console for errors (F12 → Console)
- Network tab: POST /shows/:id/book returns 200?
```

### Backend Issues (if needed)

#### Q: Express server crashes on start
```bash
# Port 4000 in use?
lsof -i :4000  # macOS/Linux
netstat -ano | findstr :4000  # Windows

# Kill the process:
kill -9 <PID>  # or use Windows Task Manager
```

#### Q: "CORS error" in frontend
```
✓ Backend should have:
app.use(cors());

✓ If missing:
npm install cors
import cors from 'cors';
app.use(cors());
```

---

## 📚 Additional Resources

### Related Docs
- [Backend README](./README_BOOKING.md) - Server setup, API endpoints
- [Scaling Architecture](./SCALING_ARCHITECTURE.md) - Production deployment guide

### Technologies
- **React 18.2**: UI framework
- **TypeScript 5**: Type safety
- **Vite 5**: Build tool & dev server
- **Tailwind CSS 3.4**: Utility CSS
- **React Router 6.12**: Client routing

### Performance Tips
1. **Polling Optimization**: Disable live updates when not needed (toggle OFF)
2. **Form Validation**: Real-time checking prevents submit errors
3. **Image Optimization**: Consider lazy-loading seat grid for large shows
4. **Caching**: Browser caches API responses (Check Network tab → Cache-Control)

---

## 🎯 Next Steps

### For Developers
1. Implement authentication (OAuth2/JWT)
2. Add payment gateway integration (Razorpay, Stripe)
3. Email confirmations (Nodemailer)
4. Mobile app (React Native)

### For DevOps
1. Docker containerization
2. CI/CD pipeline (GitHub Actions)
3. Load testing (k6, Apache JMeter)
4. CDN for static assets (Cloudflare, AWS CloudFront)

---

**Version**: 1.0  
**Last Updated**: December 2024  
**Status**: Production Ready ✓
