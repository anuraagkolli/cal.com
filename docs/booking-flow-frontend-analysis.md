# Cal.com Booking Flow Frontend Analysis — Phase 1

> **Date:** 2026-03-18
> **Scope:** Component tree mapping, mixed-concern files, prop drilling, UI duplication, hooks issues
> **Method:** Static source code analysis (no runtime)

---

## 1. Component Tree

The booking flow follows this hierarchy from page entry:

```
/[user]/[type]/page.tsx (73 lines)
└─ users-type-public-view.tsx (56 lines)
   └─ BookerWebWrapper.tsx (272 lines) — useEvent(), useSlots(), useBookings()
      └─ Booker.tsx (695 lines) ⭐ — Zustand store, layout orchestration
         ├─ Header
         ├─ Calendar Section
         │   ├─ LargeCalendar (87 lines) — month view
         │   ├─ OverlayCalendar (324 lines total) — week view
         │   └─ DatePicker (171 lines) — mobile
         ├─ Time Slot Section
         │   └─ AvailableTimeSlots (262 lines) — slot fetching wrapper
         │       ├─ AvailableTimesHeader (75 lines)
         │       └─ AvailableTimes (342 lines) — slot grid/list
         │           └─ SlotItem — final consumer of most drilled props
         ├─ Event Meta Panel
         │   └─ EventMeta (279 lines)
         │       ├─ Title, Duration, Details, Locations
         │       ├─ Members, Price, Occurrences
         │       └─ AvailableEventLocations
         ├─ Booking Form
         │   ├─ BookFormAsModal (112 lines)
         │   └─ BookEventForm (337 lines) — form fields, validation
         │       └─ BookingFields (263 lines) — custom field rendering
         └─ Modals
             ├─ VerifyCodeDialog (132 lines)
             └─ RedirectToInstantMeetingModal (116 lines)

/booking/[uid]/page.tsx (63 lines) — confirmation
└─ bookings-single-view.tsx (1358 lines) ⭐ — success/details page
```

**Platform variant:** `BookerPlatformWrapper.tsx` (617 lines) in `packages/platform/atoms/booker/`

### Entry Points

| Route | File | Lines |
|-------|------|-------|
| `/[user]/[type]` | `apps/web/app/(booking-page-wrapper)/[user]/[type]/page.tsx` | 73 |
| `/team/[slug]/[type]` | `apps/web/app/(booking-page-wrapper)/team/[slug]/[type]/page.tsx` | 107 |
| `/org/[orgSlug]/[user]/[type]` | `apps/web/app/(booking-page-wrapper)/org/[orgSlug]/[user]/[type]/page.tsx` | 92 |
| `/booking/[uid]` | `apps/web/app/(booking-page-wrapper)/booking/[uid]/page.tsx` | 63 |
| `/d/[link]/[slug]` | `apps/web/app/(booking-page-wrapper)/d/[link]/[slug]/page.tsx` | 39 |

### State Management

The booker uses a **Zustand store** (`packages/features/bookings/Booker/store.ts`) with context provider (`BookerStoreProvider.tsx`, 113 lines). Store manages:
- `state`: `"loading"` | `"selecting_date"` | `"selecting_time"` | `"booking"`
- `selectedDate`, `selectedTimeslot`, `layout`, `bookingData`, `seatedEventData`, `rescheduleUid`, `formValues`, `timezone`
- 30+ total state properties (see §5 for issues)

### Flow Diagram

```
USER VISIT → Page Route → getServerSideProps → LegacyPage
  → BookerWebWrapper (data fetching: useEvent, useSlots, useBookings)
    → Booker (state management + layout orchestration)
      → Calendar (date selection) → AvailableTimeSlots → AvailableTimes (time selection)
        → BookEventForm (form fill) → Submit → /booking/[uid] (confirmation)
```

---

## 2. Large Files Mixing tRPC + Rendering (>300 lines)

These files handle both data fetching (tRPC hooks) and JSX rendering — candidates for splitting into hooks + presentation components.

| File | Lines | tRPC Calls | Severity |
|------|-------|------------|----------|
| `apps/web/modules/bookings/views/bookings-single-view.tsx` | **1358** | 2 mutations (`submitRating`, `markHostAsNoShow`) | **Critical** |
| `apps/web/modules/bookings/components/BookingDetailsSheet.tsx` | **1105** | 1 query (`getBookingDetails`) | **Critical** |
| `apps/web/modules/event-types/views/event-types-listing-view.tsx` | **1107** | 5 calls (`getEventTypesFromGroup` infinite query, `eventTypeOrder`, `update`, `delete`, `useUtils`) | **Critical** |
| `apps/web/modules/event-types/components/locations/HostLocations.tsx` | **889** | 1 mutation (`massApplyHostLocation`) | **High** |
| `apps/web/modules/event-types/components/EventTypeWebWrapper.tsx` | **440** | 4 calls (`eventTypes.get`, `apps.integrations`, `update`, `delete`) | **High** |
| `apps/web/modules/bookings/components/BookingListContainer.tsx` | **317** | 1 query (`bookings.get`) | **Medium** |
| `apps/web/modules/event-types/components/tabs/webhooks/EventWebhooksTab.tsx` | **310** | 4 calls (`webhook.list`, `apps.integrations`, `webhook.edit`, `webhook.create`) | **Medium** |
| `apps/web/modules/event-types/components/tabs/workflows/EventWorkflowsTab.tsx` | **313** | 3 calls (`workflows.activateEventType`, `workflows.list`, `workflows.create`) | **Medium** |

### Notable hook file (not a component but architecturally problematic):
- **`apps/web/modules/bookings/hooks/useBookings.ts`** (583 lines) — 3 mutation types with 100+ line `onSuccess` callbacks mixing navigation, SDK events, URL manipulation, and redirect logic.

---

## 3. Prop Drilling Chains (3+ levels)

### Primary Drilling Path

The most significant drilling chain runs through:

```
Booker → AvailableTimeSlots → AvailableTimes → SlotItem
```

Both `AvailableTimeSlots` and `AvailableTimes` act as **pure pass-throughs** for many props, using spread operators (`{...props}`) to forward them.

| Drilled Prop | Depth | Intermediate Pass-Throughs | Final Consumer |
|---|---|---|---|
| `loadingStates` | **4 levels** | AvailableTimeSlots, AvailableTimes | SlotItem |
| `renderConfirmNotVerifyEmailButtonCond` | **4 levels** | AvailableTimeSlots, AvailableTimes | SlotItem |
| `shouldRenderCaptcha` | **4 levels** | AvailableTimeSlots, AvailableTimes | SlotItem |
| `watchedCfToken` | **4 levels** | AvailableTimeSlots, AvailableTimes | SlotItem |
| `confirmButtonDisabled` | **4 levels** | AvailableTimeSlots, AvailableTimes | SlotItem |
| `event` (price/seats/metadata) | **4 levels** | AvailableTimeSlots, AvailableTimes | SlotItem |
| `unavailableTimeSlots` | **3 levels** | AvailableTimeSlots, AvailableTimes | SlotItem |
| `customClassNames` | **3 levels** | AvailableTimeSlots | AvailableTimesHeader, AvailableTimes |
| `skipConfirmStep` | **3 levels** | AvailableTimeSlots, AvailableTimes | SlotItem |
| `seatsPerTimeSlot` / `showAvailableSeatsCount` | **3 levels** | AvailableTimeSlots, AvailableTimes | SlotItem |

### What's Already in Zustand (NOT drilled)

`selectedDate`, `selectedTimeslot`, `state`, `layout`, `bookingData`, `seatedEventData`, `rescheduleUid`, `tentativeSelectedTimeslots`, `timezone`

### Recommendation

Extend the BookerStore with a `confirmationUI` slice to hold `loadingStates`, `confirmButtonDisabled`, `shouldRenderCaptcha`, `watchedCfToken`, and `renderConfirmNotVerifyEmailButtonCond`. This eliminates AvailableTimeSlots/AvailableTimes as pass-through intermediaries for these props.

---

## 4. Duplicated UI Patterns

### Patterns that should be in `packages/ui` but are reimplemented locally

| Pattern | Duplicated In | Est. Savings |
|---|---|---|
| **Multi-select with avatars** | `packages/features/eventtypes/components/CheckedTeamSelect.tsx` (231 lines) + `ChildrenEventTypeSelect.tsx` (198 lines) — nearly identical: avatar display, auto-animate, badge status, react-select | **~400 lines** |
| **Location selection/display** | Event type `Locations.tsx` (438 lines) + booking `Locations.tsx` (69 lines) + `LocationInput.tsx`, `DefaultLocationSettings.tsx`, `HostLocations.tsx` | **~300 lines** |
| **Skeleton/loading states** | `BookEventForm/Skeleton.tsx` (29 lines), `event-meta/Skeleton.tsx` (19 lines), `event-types/SkeletonLoader.tsx` (103 lines) — all compose `SkeletonText` manually with hardcoded dimensions | **~150 lines** |
| **Event meta info blocks** | `EventMetaBlock` component exists locally in booking but not exported to `@calcom/ui`; pattern reused across Duration, Price, Location, Details | **~100 lines** |
| **Timezone selector** | `packages/features/timezone/components/TimezoneSelectComponent.tsx` (194 lines, generic) + `apps/web/modules/timezone/components/TimezoneSelect.tsx` (60 lines, tRPC wrapper) | **~60 lines** |
| **Price display** | `packages/features/bookings/components/event-meta/Price.tsx` (29 lines) + inline `Intl.NumberFormat` in BookingFields | **~30 lines** |
| **Time format toggle** | `packages/features/bookings/components/TimeFormatToggle.tsx` (28 lines) — local to bookings, not shared | **~30 lines** |
| **Confirmation dialog** | Already consolidated in `@calcom/ui` ✅ | N/A |

**Total potential savings: ~1,070+ lines**

---

## 5. Hooks Issues

### High Severity

#### 5.1 `useSlots.ts:140-155` — Stale closure in slot reservation interval
The `useEffect` sets up an interval calling `handleReserveSlot()`, but dependencies are `[event?.id, timeSlotToBeBooked]` — missing `eventDuration` and `selectedDuration`. If duration changes, the reservation uses the old duration. The `eslint-disable-next-line` comment confirms this was intentionally suppressed.

#### 5.2 `useBookingCalendarData.ts:68` — O(n²) recurring info lookup
`data.recurringInfo.find()` is called for every booking in the list. With 100 bookings × 50 recurring items = 5,000 operations. Should use a Map for O(1) lookup.

#### 5.3 `useLocalSet.tsx:23-32` — O(n) deletion on a Set
Uses `Set.forEach()` to find and delete items by `externalId`. A Map keyed by `externalId` would provide O(1) lookups.

#### 5.4 `useSlots.ts:38-45` — Unmemoized array passed as tRPC query param
`slotsToCheck` creates new objects with `.map()` on every render without `useMemo`. This array is passed to a tRPC query, potentially triggering unnecessary refetches.

#### 5.5 `useBookingForm.ts:101-102` — Unmemoized `watch()` values
`bookingForm.watch("responses.email")` and `watch("responses.name")` return new references on every render, causing cascading re-renders in child components.

### Medium Severity

#### 5.6 BookerStore (`store.ts`) — Monolithic Zustand store with 30+ properties
The store combines event info, selection state, form state, UI state, booking details, CRM data, and platform config. Any state change re-renders all subscribers. Should be split into ~5 focused stores:
- `useBookerEventStore` — username, eventSlug, eventId, isTeamEvent
- `useBookerSelectionStore` — selectedDate, selectedDuration, selectedTimeslot
- `useBookerFormStore` — formValues, selectedDatesAndTimes
- `useBookerUIStore` — layout, state, month, dayCount
- `useBookerBookingStore` — rescheduleUid, bookingUid, bookingData

#### 5.7 `useInitialFormValues.ts:87-212` — 12-dependency useEffect with async IIFE
Race conditions possible if dependencies change while parsing is in flight. `stableHashExtraOptions` computed on line 67 without memoization.

#### 5.8 `useBookings.ts` — 583 lines, 3 mutations with oversized callbacks
Large `onSuccess` callbacks (100+ lines each) mix navigation, SDK events, URL manipulation. Components using this hook receive all three mutations even if they only need one.

#### 5.9 `useBookingStatusTab.ts:47-52` — `t` function dependency defeats memoization
The translation function `t` is likely a new reference every render, causing `useMemo` to recompute tab options unnecessarily.

#### 5.10 `useOverlayCalendar.ts:27-75` — Split initialization effects
Two `useEffect` calls for related initialization logic. Dependencies include `hasItem` and `set` from `useLocalSet`, which may create new references each render.

### Low Severity

#### 5.11 `useAvailableTimeSlots.ts:31-49` — Unnecessary dayjs → Date → string roundtrip
Creates dayjs objects and calls `.toDate()` for every slot, then converts back to strings for display.

#### 5.12 `useBookerLayout.ts:37-39` — Stale `useRef` never updated
`columnViewExtraDays` ref holds initial value but is never updated. Likely incomplete implementation.

#### 5.13 `useBookingCursor.ts:14-17` — Premature memoization
`useMemo` wrapping a simple `.findIndex()` call. The memoization overhead exceeds the computation cost.

---

## Top 5 Refactoring Priorities

| # | Target | Concern | Impact | Effort | Rationale |
|---|--------|---------|--------|--------|-----------|
| **1** | `bookings-single-view.tsx` (1358 lines) | Component size + mixed concerns | **Critical** | Medium | Largest file in the flow. Split into `BookingSuccessPage` (rendering) + `useBookingDetails` hook (data). |
| **2** | Booker → SlotItem prop drilling (5+ props, 4 levels) | Prop drilling | **High** | Low | Extend BookerStore with confirmation/UI state slice. Eliminates AvailableTimeSlots/AvailableTimes as pass-throughs. Lowest effort, highest clarity gain. |
| **3** | BookerStore monolith (30+ state props) | Hooks/state architecture | **High** | Medium | Split into 4-5 focused stores to prevent unnecessary re-renders across the entire booker tree. |
| **4** | `event-types-listing-view.tsx` (1107 lines, 5 tRPC calls) | Component size + mixed concerns | **High** | Medium | Extract `useEventTypesList` hook. Split into `EventTypeListPage` + `EventTypeGroup` + `EventTypeActions`. |
| **5** | `useSlots.ts` stale closure (missing deps in interval effect) | **Correctness bug** | **High** | Low | Fix useEffect dependencies to prevent wrong-slot reservation. Immediate correctness issue, not just tech debt. |

---

## Appendix: File Index

### Core Booker Components
| File | Path | Lines |
|------|------|-------|
| BookerWebWrapper | `apps/web/modules/bookings/components/BookerWebWrapper.tsx` | 272 |
| Booker | `apps/web/modules/bookings/components/Booker.tsx` | 695 |
| AvailableTimeSlots | `apps/web/modules/bookings/components/AvailableTimeSlots.tsx` | 262 |
| AvailableTimes | `apps/web/modules/bookings/components/AvailableTimes.tsx` | 342 |
| AvailableTimesHeader | `apps/web/modules/bookings/components/AvailableTimesHeader.tsx` | 75 |
| DatePicker | `apps/web/modules/bookings/components/DatePicker.tsx` | 171 |
| EventMeta | `apps/web/modules/bookings/components/EventMeta.tsx` | 279 |
| BookEventForm | `apps/web/modules/bookings/components/BookEventForm/BookEventForm.tsx` | 337 |
| BookingFields | `apps/web/modules/bookings/components/BookEventForm/BookingFields.tsx` | 263 |
| BookFormAsModal | `apps/web/modules/bookings/components/BookEventForm/BookFormAsModal.tsx` | 112 |

### Hooks
| File | Path | Lines |
|------|------|-------|
| useBookings | `apps/web/modules/bookings/hooks/useBookings.ts` | 583 |
| useSlots | `apps/web/modules/bookings/hooks/useSlots.ts` | 169 |
| useBookingListData | `apps/web/modules/bookings/hooks/useBookingListData.ts` | 127 |
| useBookingForm | `packages/features/bookings/Booker/hooks/useBookingForm.ts` | ~102 |
| useInitialFormValues | `packages/features/bookings/Booker/hooks/useInitialFormValues.ts` | ~212 |
| useLocalSet | `packages/features/bookings/Booker/hooks/useLocalSet.tsx` | ~58 |
| useBookerLayout | `packages/features/bookings/Booker/hooks/useBookerLayout.ts` | ~39 |

### Store
| File | Path | Lines |
|------|------|-------|
| BookerStoreProvider | `packages/features/bookings/Booker/BookerStoreProvider.tsx` | 113 |
| store | `packages/features/bookings/Booker/store.ts` | ~600 |
