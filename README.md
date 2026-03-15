# LocalJobs MVP — Walkthrough

## What Was Built

A cross-platform service marketplace MVP (Uber for local jobs) built with **Expo + React Native** targeting iOS and Android. Running via Expo Web at `http://localhost:8081`.

### App Recording
![App Auth & Dashboard Flow](app_auth_flow_1773599471639.webp)

---

## Screenshots

````carousel
![Welcome Screen](welcome_screen_1773599509204.png)
<!-- slide -->
![Login Screen](login_screen_1773599538539.png)
<!-- slide -->
![Register Screen](register_screen_1773599529792.png)
<!-- slide -->
![Customer Dashboard](dashboard_screen_1773599548379.png)
<!-- slide -->
![Post a Job](post_job_screen_1773599562399.png)
````

---

## Features Implemented

| Feature | Status | Details |
|---|---|---|
| **Service Provider Registration** | ✅ | Category picker, bio, hourly rate, role toggle |
| **Customer Registration** | ✅ | Name, email, password, location |
| **Login + Role-Based Routing** | ✅ | Auto-routes to Customer or Provider tabs |
| **Job Posting** | ✅ | Title, description, category, budget range, urgency |
| **Provider Browse & Bid** | ✅ | Filter by category, place bid with message |
| **Accept Bid + Checkout** | ✅ | Stripe-style card UI, 2s processing, success state |
| **User Reviews & Ratings** | ✅ | 5-star interactive rating + text comment |
| **Provider Profile** | ✅ | Public profile with stats, bio, all reviews |
| **Earnings Dashboard** | ✅ | Weekly/total earnings, payment history |
| **Notifications** | ✅ | In-app list with unread badge |
| **Mark Job Complete** | ✅ | Provider completes → customer gets notified |

---

## Project Structure

```
localjobs/
├── App.js                        # Root providers + NavigationContainer
├── src/
│   ├── constants/theme.js        # Design tokens (colors, fonts, spacing)
│   ├── data/mockData.js          # Seed data: users, jobs, reviews, notifs
│   ├── context/
│   │   ├── AuthContext.js        # Auth: login, register, logout
│   │   ├── JobContext.js         # Jobs: post, bid, accept, complete
│   │   └── AppContext.js         # Reviews, notifications, payments
│   ├── navigation/AppNavigator.js# Auth guard + role-based tab/stack nav
│   ├── components/ui/            # Button, Card, Input, StarRating, Avatar, Badge
│   ├── components/jobs/          # JobCard, BidCard
│   ├── components/provider/      # ProviderCard
│   └── screens/
│       ├── auth/                 # Welcome, Login, Register
│       ├── customer/             # Home, PostJob, MyJobs, JobDetail, Checkout, LeaveReview
│       ├── provider/             # Dashboard, BrowseJobs, JobBid, ActiveJobs, Earnings
│       └── shared/               # ProviderProfile, Notifications, Settings
```

---

## How to Run

```powershell
cd C:\Users\User\.gemini\antigravity\scratch\localjobs

# Web (instant preview)
npx expo start --web

# Android (with Android Studio + emulator)
npx expo start --android

# iOS (macOS + Xcode required)
npx expo start --ios
```

### Demo Accounts (pre-seeded)

| Role | Email | Password |
|---|---|---|
| Customer | `customer@demo.com` | `demo123` |
| Service Provider | `provider@demo.com` | `demo123` |

---

## Verification Results

All core flows tested via Expo Web browser:

- ✅ Welcome screen loads with role selection CTAs
- ✅ Registration form (customer + provider variants with category picker)
- ✅ Login with demo account auto-fill
- ✅ Customer dashboard with category grid + active jobs
- ✅ Post Job form with all fields
- ✅ App navigation (tabs, stack pushes) — no crashes
