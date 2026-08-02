

# RIDE-003 — Integration Map
**DrippleX Ride Customer UI × Backend**

> **Purpose:** Single source of truth for wiring the DrippleX Ride Customer UI (31 screens) to the backend. Defines every API endpoint, WebSocket event, shared hook, state model, and component boundary. Do not modify screen layouts — replace only mock data and placeholder handlers with live backend calls.

---

## 1. Screen Inventory & Backend Mapping

### Pre-Ride Screens
| Screen | Nav Key | Data Requirements | Backend Source |
|--------|---------|-------------------|----------------|
| Ride Home | `ridehome` | User name, saved places, promo balance | `GET /users/me`, `GET /ride/saved-places` |
| Ride Home Extended | `ridehomeplus` | Same + referral stats | `GET /ride/referral/stats` |
| Destination Search | `ridesearch` | Place autocomplete | `GET /ride/places/autocomplete?q=` |
| Pickup Confirm | `ridepickup` | Resolved coordinates | `POST /ride/geocode` |
| Fare Estimate | `ridefare` | Fare for route | `POST /ride/estimate` |
| Saved Places | `ridesaved` | Home, Work, recents | `GET /ride/saved-places` |
| Schedule Ride | `rideschedule` | Future fare estimate | `POST /ride/estimate` with `scheduled_at` |
| Promo Code | `ridepromo` | Promo validation | `POST /ride/promos/apply` |
| Referral | `ridereferral` | Code, earnings, rank | `GET /ride/referral` |

### Matching & En-Route Screens
| Screen | Nav Key | Data Requirements | Backend Source |
|--------|---------|-------------------|----------------|
| Finding Driver | `ridefinding` | Trip status, nearby drivers | WS: `trip.searching`, `trip.assigned` |
| Driver En Route | `rideenroute` | Driver location, ETA | WS: `driver.location` |
| Driver Assigned | `rideassigned` | Driver + vehicle info | `GET /ride/trips/:id/driver` |
| Driver Profile | `ridedriver` | Full profile, reviews | `GET /drivers/:id/profile` |
| Driver Arrived | `ridearrived` | Verify code | WS: `trip.driver_arrived` → `{ verify_code }` |
| Driver Arrived Extended | `ridearrivedplus` | Verify code + wait fee | WS: `trip.waiting_fee_started` |
| Passenger Waiting | `ridepaxwait` | Verify code display | From `trip.driver_arrived` payload |

### Active Ride Screens
| Screen | Nav Key | Data Requirements | Backend Source |
|--------|---------|-------------------|----------------|
| Ride In Progress | `rideinprogress` | Live coordinates, ETA | WS: `driver.location` every ~3s |
| Live Tracking | `ridelivetrack` | Same + share link | WS + `GET /ride/trips/:id/share-link` |
| Share Trip | `rideshare` | Share URL, QR | `GET /ride/trips/:id/share-link` |
| Emergency SOS | `ridesos` | Trip ID, driver info, GPS | Trip state + device GPS |

### Trip Completion Screens
| Screen | Nav Key | Data Requirements | Backend Source |
|--------|---------|-------------------|----------------|
| Trip Completed | `ridecomplete` | Final fare, summary | WS: `trip.completed` |
| Payment | `ridepayment` | Payment methods, fare | `GET /wallet/payment-methods` |
| OPay Payment | `rideopay` | OPay session | `POST /payments/opay/initiate` |
| Cash Payment | `ridecash` | Fare confirmation | Trip state only |
| Payment Success | `ridepaysuccess` | Txn ID, amount | `POST /ride/trips/:id/pay` |
| Tip Driver | `ridetip` | Tip amount | `POST /ride/trips/:id/tip` |
| Rate Driver | `riderating` | Stars, tags | `POST /ride/trips/:id/rating` |
| Trip Receipt | `ridereceipt` | Full breakdown, PDF | `GET /ride/trips/:id/receipt` |
| Report Trip | `ridereport` | Issue category | `POST /ride/trips/:id/report` |

### History Screens
| Screen | Nav Key | Data Requirements | Backend Source |
|--------|---------|-------------------|----------------|
| Ride History | `ridehistory` | Paginated trips | `GET /ride/trips?page=&status=&limit=20` |
| Ride Detail | `ridedetail` | Single trip full data | `GET /ride/trips/:id` |

---

## 2. Ride State Machine

IDLE → (POST /ride/trips) → SEARCHING → (trip.assigned) → DRIVER_ASSIGNED → (driver.location) → DRIVER_EN_ROUTE → (trip.driver_arrived) → DRIVER_ARRIVED → (trip.started) → IN_PROGRESS → (trip.completed) → COMPLETED → (POST /ride/trips/:id/pay) → SETTLED

CANCELLED ← any state


```typescript
type RideStatus =
  | 'idle' | 'searching' | 'driver_assigned' | 'driver_en_route'
  | 'driver_arrived' | 'in_progress' | 'completed' | 'cancelled' | 'settled';

interface ActiveTrip {
  id: string;
  status: RideStatus;
  origin: LatLng;
  destination: LatLng;
  fare_estimate: FareEstimate;
  driver?: DriverProfile;
  verify_code?: string;
  share_url?: string;
  waiting_fee_started_at?: number;
  completed_at?: number;
  receipt?: TripReceipt;
}

3. Core TypeScript Types

interface LatLng { lat: number; lng: number; }

interface FareEstimate {
  base_fare: number;
  distance_km: number;
  distance_charge: number;
  duration_min: number;
  time_charge: number;
  subtotal: number;
  surge_multiplier: number;
  surge_active: boolean;
  promo_discount: number;
  promo_code?: string;
  total: number;
  currency: 'NGN';
}

interface DriverProfile {
  id: string;
  name: string;
  avatar_initials: string;
  avatar_url?: string;
  rating: number;
  total_trips: number;
  level: 'Standard' | 'Silver' | 'Gold' | 'Platinum';
  verified: boolean;
  vehicle: {
    make: string; model: string; year: number;
    color: string; plate: string; photo_url?: string;
  };
  phone: string;
  reviews: Array<{
    passenger_name: string; text: string; stars: number; date: string;
  }>;
}

interface TripReceipt {
  trip_id: string;
  date: string;
  origin_label: string;
  destination_label: string;
  distance_km: number;
  duration_min: number;
  breakdown: {
    base_fare: number; distance_charge: number; time_charge: number;
    waiting_charge: number; subtotal: number; promo_discount: number; total: number;
  };
  payment_method: 'wallet' | 'card' | 'cash' | 'opay';
  payment_last4?: string;
  txn_id: string;
  driver: { name: string; avatar_initials: string; rating: number; };
  pdf_url?: string;
}

interface SavedPlace {
  id: string; label: string; address: string;
  coordinates: LatLng; icon: string;
}

interface ReferralStats {
  code: string; friends_referred: number;
  total_earned_ngn: number; weekly_rank: number; share_url: string;
}

4. WebSocket Schema

Connection: wss://api.dripplexapp.com/ws?token=<jwt>

Client → Server:

{ type: 'subscribe_trip',   trip_id: string }
{ type: 'unsubscribe_trip', trip_id: string }
{ type: 'passenger_boarded', trip_id: string }

Server → Client:
Event	Payload	Screen Transition
trip.searching	{ trip_id }	FindingDriverScreen
trip.assigned	{ trip_id, driver: DriverProfile, eta_seconds }	DriverAssignedScreen
driver.location	{ trip_id, lat, lng, bearing, eta_seconds }	Update map pin
trip.driver_arrived	{ trip_id, verify_code, free_wait_minutes }	DriverArrivedScreen
trip.waiting_fee_started	{ trip_id, fee_per_min_ngn }	Start fee timer
trip.started	{ trip_id, started_at }	RideInProgressScreen
trip.completed	{ trip_id, summary, receipt }	TripCompletedScreen
trip.cancelled	{ trip_id, reason, cancelled_by }	Cancellation dialog
payment.success	{ trip_id, txn_id, amount, method }	WalletPaySuccessScreen
payment.failed	{ trip_id, reason }	Payment error
5. Hook Interfaces

// useRide — central state machine + WebSocket
interface UseRideReturn {
  trip: ActiveTrip | null;
  status: RideStatus;
  isLoading: boolean;
  error: string | null;
  estimateFare: (origin: LatLng, dest: LatLng, promo?: string) => Promise<FareEstimate>;
  bookRide: (origin: LatLng, dest: LatLng, method: PaymentMethod, promo?: string) => Promise<void>;
  cancelRide: (tripId: string) => Promise<void>;
  confirmBoarded: (tripId: string) => Promise<void>;
}

// useRideTracking — live driver location stream
interface UseRideTrackingReturn {
  driverLocation: LatLng | null;
  driverBearing: number;
  etaSeconds: number | null;
  etaLabel: string;
  distanceRemaining: string;
  isConnected: boolean;
}

// useRidePayment
interface UseRidePaymentReturn {
  paymentMethods: PaymentMethod[];
  selectedMethod: PaymentMethod | null;
  promoDiscount: number;
  finalTotal: number;
  isProcessing: boolean;
  setSelectedMethod: (m: PaymentMethod) => void;
  applyPromo: (code: string) => Promise<{ valid: boolean; discount: number; message: string }>;
  removePromo: () => void;
  submitPayment: (tripId: string) => Promise<{ txn_id: string }>;
  initOPay: (tripId: string) => Promise<{ session_token: string }>;
}

// useRideDriver
interface UseRideDriverReturn {
  driver: DriverProfile | null;
  isLoading: boolean;
  callDriver: () => void;
  submitRating: (tripId: string, stars: number, tags: string[], comment: string) => Promise<void>;
  submitTip: (tripId: string, amountNgn: number) => Promise<void>;
}

// useSavedPlaces
interface UseSavedPlacesReturn {
  places: SavedPlace[];
  addPlace: (label: string, address: string, coords: LatLng) => Promise<void>;
  updatePlace: (id: string, updates: Partial<SavedPlace>) => Promise<void>;
  deletePlace: (id: string) => Promise<void>;
}

// usePlaceSearch — 300ms debounce
interface UsePlaceSearchReturn {
  query: string;
  setQuery: (q: string) => void;
  results: PlaceResult[];
  isLoading: boolean;
  selectPlace: (place: PlaceResult) => void;
  selectedPlace: PlaceResult | null;
}

// useRideHistory — infinite scroll
interface UseRideHistoryReturn {
  trips: TripSummary[];
  isLoading: boolean;
  hasMore: boolean;
  fetchMore: () => void;
  statusFilter: RideStatus | 'all';
  setStatusFilter: (f: RideStatus | 'all') => void;
  getTrip: (id: string) => Promise<ActiveTrip>;
  getReceipt: (id: string) => Promise<TripReceipt>;
  reportTrip: (id: string, category: string, description: string) => Promise<void>;
}

// useShareTrip
interface UseShareTripReturn {
  shareUrl: string | null;
  isLoading: boolean;
  copyLink: () => Promise<void>;
  copied: boolean;
  shareViaWhatsApp: () => void;
}

// useReferral
interface UseReferralReturn {
  stats: ReferralStats | null;
  isLoading: boolean;
  copyCode: () => Promise<void>;
  copied: boolean;
}

6. All REST Endpoints

Base: https://api.dripplexapp.com/v1 — Bearer token required

POST   /ride/trips                    Book ride (add scheduled_at for scheduling)
GET    /ride/trips                    List trips (?page &status &limit=20)
GET    /ride/trips/:id                Single trip
DELETE /ride/trips/:id                Cancel trip
POST   /ride/trips/:id/pay            Pay → { txn_id, status }
POST   /ride/trips/:id/rating         Rate driver → { stars, tags, comment }
POST   /ride/trips/:id/tip            Tip → { amount }
POST   /ride/trips/:id/report         Report → { category, description, photos[] }
GET    /ride/trips/:id/receipt        Full receipt + pdf_url
GET    /ride/trips/:id/share-link     Public share URL → { url, expires_at }
GET    /ride/trips/:id/driver         Assigned driver profile
POST   /ride/estimate                 Fare calculation → FareEstimate
GET    /ride/promos                   Available promos
POST   /ride/promos/apply             Validate promo → { valid, discount, new_total }
GET    /ride/places/autocomplete      Search (?q &sessiontoken)
POST   /ride/geocode                  LatLng → address
GET    /ride/saved-places             List saved places
POST   /ride/saved-places             Create saved place
PUT    /ride/saved-places/:id         Update
DELETE /ride/saved-places/:id         Delete
GET    /ride/referral                 Stats + code
GET    /drivers/:id/profile           Full driver profile
GET    /wallet/payment-methods        Saved payment methods
POST   /payments/opay/initiate        Start OPay → { session_token }
POST   /payments/opay/verify          Complete OPay
GET    /users/me                      Current user profile

7. Implementation Checklist
Step 1 — Hooks (no visual changes)

    src/hooks/useRide.ts
    src/hooks/useRideTracking.ts
    src/hooks/useRidePayment.ts
    src/hooks/useRideDriver.ts
    src/hooks/useSavedPlaces.ts
    src/hooks/usePlaceSearch.ts
    src/hooks/useRideHistory.ts
    src/hooks/useRideSchedule.ts
    src/hooks/useShareTrip.ts
    src/hooks/useReferral.ts
    src/context/RideProvider.tsx

Step 2 — Wire screens (preserve all layouts)

    DestinationSearchScreen → live autocomplete
    FareEstimateScreen → live fare API
    PaymentScreen → live payment methods
    FindingDriverScreen → WS trip.assigned transition
    DriverEnRouteScreen → live map
    DriverArrivedScreen → verify code from WS
    RideInProgressScreen → live tracking
    TripCompletedScreen → WS trip.completed data
    OPayPaymentScreen → real OPay session
    TipDriverScreen → real submission
    RateDriverScreen → real submission
    TripReceiptScreen → real data + PDF
    ReportTripScreen → real submission
    RideHistoryScreen → paginated real data
    SavedPlacesScreen → full CRUD
    ScheduleRideScreen → booking with scheduled_at
    PromoCodeScreen → real validation
    ReferralScreen → real stats
    EmergencySOSScreen → SOS endpoint
    ShareTripScreen → real URL + QR

Step 3 — Map

    Replace SVG MapCanvas with Google Maps SDK
    Animate driver pin from driver.location WS events
    Render encoded polyline from fare estimate

8. Capability Gaps (verify before implementing)
Gap	Screen	Question
OPay JS SDK vs server-side	rideopay	Does initiate return session_token for frontend SDK?
Driver phone masking	rideassigned	Real number or Twilio proxy?
Public share URL	rideshare	Is share-link publicly accessible without auth?
Report photo upload	ridereport	Does endpoint accept multipart/form-data?
SOS backend	ridesos	Is there POST /ride/trips/:id/sos beyond tel:?
Receipt PDF	ridereceipt	Does receipt include pdf_url?
Driver avatar	ridedriver	Is avatar_url populated in production?

DrippleX RIDE-003 · Figma → Backend Integration Map
