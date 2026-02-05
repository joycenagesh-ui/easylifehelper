# EasyLife Helpers - Complete Documentation Book

## A Comprehensive Guide to India's Premier Freelance Service Platform

**Version:** 1.0.0  
**Last Updated:** January 2026  
**Platform:** React Native Mobile Application with Express.js Backend

---

# Table of Contents

1. [Executive Summary](#executive-summary)
2. [Project Overview](#project-overview)
3. [Technology Stack](#technology-stack)
4. [System Architecture](#system-architecture)
5. [User Types & Roles](#user-types--roles)
6. [Complete Services Catalog (70+ Services)](#complete-services-catalog)
7. [Core Features](#core-features)
8. [Database Schema](#database-schema)
9. [API Endpoints](#api-endpoints)
10. [Screen-by-Screen Breakdown](#screen-by-screen-breakdown)
11. [Integrations](#integrations)
12. [Payment & Billing System](#payment--billing-system)
13. [Rewards & Referral System](#rewards--referral-system)
14. [Safety & Security Features](#safety--security-features)
15. [Admin Dashboard](#admin-dashboard)
16. [Deployment Guide](#deployment-guide)
17. [Development Roadmap](#development-roadmap)
18. [Wireframes & User Flows](#wireframes--user-flows)
19. [Prompts & Development History](#prompts--development-history)
20. [Technical Specifications](#technical-specifications)

---

# Executive Summary

EasyLife Helpers is a comprehensive 2-in-1 mobile application designed specifically for the Indian market, connecting customers with verified local service providers (helpers) for part-time and on-demand services.

## Key Highlights

- **70+ Services** across 12 core categories
- **Three User Types**: Customers, Helpers, and Administrators
- **Complete Verification System** with document uploads
- **Real-time Features**: Chat, Location Tracking, Notifications
- **Smart Pricing**: Hourly, Fixed, Per-Trip, and Package pricing models
- **Safety First**: OTP verification for school pickups, helper verification
- **Rewards Program**: Multi-tier loyalty system with referrals

## Business Model

- **Platform Commission**: 15% on completed bookings
- **Helper Payout**: 85% of booking amount
- **Payment Method**: Cash on Delivery (COD) with future digital payment integration

---

# Project Overview

## What is EasyLife Helpers?

EasyLife Helpers is a gig economy platform that bridges the gap between customers needing part-time help and skilled local workers seeking flexible employment opportunities. Unlike traditional service apps, EasyLife focuses on:

1. **Hourly Bookings**: Most services are priced per hour for flexibility
2. **Verified Helpers**: Complete KYC verification with Aadhar, PAN, and photo
3. **Local Focus**: Designed for Indian cities with vernacular support
4. **Safety Features**: OTP verification, live tracking, emergency contacts

## Problem Statement

In India, finding reliable part-time help is challenging:
- No standardized platform for hourly workers
- Trust issues with unknown service providers
- Difficulty in scheduling and managing bookings
- No accountability or tracking system
- Payment disputes and safety concerns

## Solution

EasyLife Helpers addresses these problems by providing:
- A unified platform with 70+ services
- Rigorous verification process for all helpers
- Real-time tracking and communication
- Transparent pricing with no hidden charges
- Rating and review system for quality assurance

---

# Technology Stack

## Frontend (Mobile App)

| Technology | Version | Purpose |
|------------|---------|---------|
| React Native | 0.79+ | Cross-platform mobile development |
| Expo SDK | 53 | Development and build tools |
| TypeScript | 5.x | Type-safe JavaScript |
| React Navigation | 7+ | Navigation and routing |
| TanStack Query | 5.x | Server state management |
| React Native Reanimated | 3.x | Smooth animations |
| Expo Location | Latest | GPS and geocoding |

## Backend (Server)

| Technology | Version | Purpose |
|------------|---------|---------|
| Node.js | 18+ | Runtime environment |
| Express.js | 4.x | Web framework |
| TypeScript | 5.x | Type safety |
| Drizzle ORM | Latest | Database ORM |
| PostgreSQL | 15+ | Primary database |
| Zod | Latest | Schema validation |

## Design System

| Element | Specification |
|---------|---------------|
| Primary Color | #F36B21 (Vibrant Orange) |
| Secondary Color | #1E3A5F (Deep Navy) |
| Success Color | #2ECC71 (Green) |
| Font Family | Nunito (Google Fonts) |
| Design Style | iOS 26 Liquid Glass |
| Border Radius | 8-40px depending on component |

## Development Tools

- **Version Control**: Git
- **Package Manager**: npm
- **Database Studio**: Drizzle Studio
- **Hosting**: Replit (Development & Production)
- **Static Deployment**: Expo static bundle

---

# System Architecture

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        MOBILE CLIENTS                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Customer   │  │    Helper    │  │    Admin     │          │
│  │     App      │  │     App      │  │     App      │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ REST API (HTTPS)
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        EXPRESS.JS SERVER                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  Auth Module │  │Booking Module│  │Payment Module│          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  Chat Module │  │Location Track│  │  Notification│          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ Drizzle ORM
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      POSTGRESQL DATABASE                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │    Users     │  │   Helpers    │  │   Bookings   │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Reviews    │  │Transactions  │  │ Notifications│          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    EXTERNAL INTEGRATIONS                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │    Twilio    │  │  Razorpay    │  │ Google Maps  │          │
│  │  (SMS/Call)  │  │  (Payments)  │  │   (Geocode)  │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

## Folder Structure

```
easylife-helpers/
├── client/                       # React Native Expo App
│   ├── App.tsx                   # Root component
│   ├── components/               # Reusable UI components
│   │   ├── BookingCard.tsx
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── EmptyState.tsx
│   │   ├── ErrorBoundary.tsx
│   │   ├── HelperCard.tsx
│   │   ├── JobRequestCard.tsx
│   │   ├── OnlineToggle.tsx
│   │   ├── ServiceCard.tsx
│   │   ├── StatsCard.tsx
│   │   ├── ThemedText.tsx
│   │   └── ThemedView.tsx
│   ├── constants/
│   │   ├── services.ts           # 70+ services catalog
│   │   └── theme.ts              # Design tokens
│   ├── contexts/
│   │   └── AuthContext.tsx       # Authentication state
│   ├── hooks/
│   │   └── useTheme.ts           # Theme hook
│   ├── lib/
│   │   ├── query-client.ts       # TanStack Query config
│   │   └── storage.ts            # AsyncStorage utilities
│   ├── navigation/
│   │   ├── CustomerTabNavigator.tsx
│   │   ├── HelperTabNavigator.tsx
│   │   └── RootStackNavigator.tsx
│   └── screens/
│       ├── SplashScreen.tsx
│       ├── LoginScreen.tsx
│       ├── UserTypeSelectionScreen.tsx
│       ├── ProfileScreen.tsx
│       ├── SettingsScreen.tsx
│       ├── customer/
│       │   ├── CustomerHomeScreen.tsx
│       │   ├── CategoryServicesScreen.tsx
│       │   ├── ServiceDetailScreen.tsx
│       │   ├── HelperSelectionScreen.tsx
│       │   ├── BookingConfirmScreen.tsx
│       │   ├── BookingsScreen.tsx
│       │   ├── BookingDetailsScreen.tsx
│       │   ├── ChatScreen.tsx
│       │   ├── LiveTrackingScreen.tsx
│       │   ├── SavedAddressesScreen.tsx
│       │   ├── RewardsScreen.tsx
│       │   ├── HelpSupportScreen.tsx
│       │   ├── InvoicesScreen.tsx
│       │   └── NotificationsScreen.tsx
│       ├── helper/
│       │   ├── HelperDashboardScreen.tsx
│       │   ├── HelperJobsScreen.tsx
│       │   ├── HelperEarningsScreen.tsx
│       │   └── HelperVerificationScreen.tsx
│       └── admin/
│           └── AdminDashboardScreen.tsx
├── server/                       # Express.js Backend
│   ├── index.ts                  # Server entry point
│   ├── routes.ts                 # API route definitions
│   ├── storage.ts                # Database operations
│   └── db.ts                     # Database connection
├── shared/
│   └── schema.ts                 # Drizzle ORM schema
├── package.json
├── tsconfig.json
└── drizzle.config.ts
```

---

# User Types & Roles

## 1. Customer

**Description**: End users who book services from helpers.

### Capabilities:
- Browse 70+ services across 12 categories
- Search and filter helpers by service, rating, price
- Book helpers for hourly or fixed-price services
- Track helper location in real-time
- Chat with helpers before and during booking
- Rate and review completed services
- Manage saved addresses (home, work, favorites)
- Earn and redeem reward points
- Refer friends and earn bonuses
- View booking history and invoices
- Get push notifications for booking updates

### Screens:
1. Home (Category grid with popular services)
2. Category Services (Service list within category)
3. Service Detail (Price, description, book now)
4. Helper Selection (Available helpers list)
5. Booking Confirmation (Schedule, address, payment)
6. My Bookings (Active and past bookings)
7. Booking Details (Full booking info with actions)
8. Chat (Real-time messaging)
9. Live Tracking (GPS tracking of helper)
10. Saved Addresses
11. Rewards & Referrals
12. Help & Support
13. Profile & Settings

## 2. Helper

**Description**: Service providers who complete jobs for customers.

### Capabilities:
- Register and complete verification
- Upload required documents (Aadhar, PAN, Photo)
- Set service offerings and availability
- Go online/offline to accept jobs
- Receive and accept/reject job requests
- Navigate to customer location
- Mark jobs as started/completed
- View earnings and transaction history
- Request withdrawals
- Chat with customers
- Receive ratings and reviews

### Verification Documents Required:
1. **Aadhar Card** (Government ID) - Mandatory
2. **PAN Card** (Tax ID) - Mandatory
3. **Profile Photo** (Recent) - Mandatory
4. **Address Proof** (Utility bill/bank statement) - Mandatory
5. **Police Verification** - Optional
6. **Skill Certificate** - Optional

### Verification Status Flow:
```
Pending → Submitted → Under Review → Approved/Rejected
```

### Screens:
1. Dashboard (Earnings summary, online toggle)
2. Job Requests (Incoming job requests)
3. Active Jobs (Current ongoing jobs)
4. Earnings (Transaction history, withdrawals)
5. Verification (Document upload)
6. Profile Settings

## 3. Admin

**Description**: Platform administrators who manage the system.

### Capabilities:
- View platform analytics and statistics
- Review and approve/reject helper verifications
- View all bookings across the platform
- Access user management
- Configure platform settings
- View revenue reports

### Dashboard Metrics:
- Total Users
- Total Helpers (Verified/Pending)
- Total Bookings
- Platform Revenue
- Pending Verifications

---

# Complete Services Catalog

## Overview

EasyLife Helpers offers **70+ individual services** across **12 core categories**, each with smart pricing models.

### Pricing Types:
- **Hourly**: Charged per hour with min/max hours
- **Fixed**: One-time fixed price
- **Per Trip**: Charged per trip/visit
- **Package**: Bundled service package

---

## Category 1: Driver Services

| Service | Description | Price (Rs.) | Type |
|---------|-------------|-------------|------|
| Personal Driver | Daily commute, office, shopping | 150/hr | Hourly (2-12 hrs) |
| Outstation Driver | Long distance travel | 200/hr | Hourly (4-24 hrs) |
| Airport Transfer | Airport pickup/drop | 500/trip | Fixed |
| Wedding/Event Driver | Special occasions | 300/hr | Hourly (4-12 hrs) |
| Night Driver | Late night service | 200/hr | Hourly (2-8 hrs) |
| Delivery Driver | Goods delivery | 180/hr | Hourly (2-8 hrs) |

---

## Category 2: Maid / Housekeeper

| Service | Description | Price (Rs.) | Type |
|---------|-------------|-------------|------|
| Daily Maid | Cleaning, sweeping, dusting | 100/hr | Hourly (1-4 hrs) |
| Cook / Meal Prep | Home cooked meals | 150/hr | Hourly (2-6 hrs) |
| Deep Cleaning | Thorough home cleaning | 120/hr | Hourly (3-8 hrs) |
| Laundry & Ironing | Washing, drying, ironing | 100/hr | Hourly (2-4 hrs) |
| Dishwashing | Utensils and kitchen | 80/hr | Hourly (1-3 hrs) |
| Full Day Helper | All household tasks | 600/day | Fixed (8 hrs) |

---

## Category 3: Personal Assistant

| Service | Description | Price (Rs.) | Type |
|---------|-------------|-------------|------|
| Errand Runner | Bills, bank, documents | 150/hr | Hourly (1-8 hrs) |
| Office Assistant | Data entry, filing | 200/hr | Hourly (2-8 hrs) |
| Queue Standing | Wait in lines | 100/hr | Hourly (1-6 hrs) |
| Moving Helper | Packing, loading | 150/hr | Hourly (2-8 hrs) |
| Elder Care Companion | Senior assistance | 180/hr | Hourly (2-8 hrs) |
| Pet Care / Walker | Dog walking, feeding | 150/hr | Hourly (1-4 hrs) |

---

## Category 4: Shopping Assistant

| Service | Description | Price (Rs.) | Type |
|---------|-------------|-------------|------|
| Grocery Shopping | Supermarket shopping | 150/hr | Hourly (1-4 hrs) |
| Vegetable/Fruit Shopping | Fresh produce | 120/hr | Hourly (1-3 hrs) |
| Medicine Pickup | Pharmacy collection | 100/trip | Fixed |
| Gift Shopping | Gift selection | 200/hr | Hourly (2-6 hrs) |
| Festival Shopping | Pooja, decorations | 150/hr | Hourly (2-6 hrs) |
| Personal Shopping | Clothes, electronics | 200/hr | Hourly (2-8 hrs) |

---

## Category 5: Labour / Helper

| Service | Description | Price (Rs.) | Type |
|---------|-------------|-------------|------|
| Loading/Unloading | Heavy lifting | 150/hr | Hourly (1-8 hrs) |
| Shifting Helper | House/office moving | 180/hr | Hourly (3-12 hrs) |
| Heavy Cleaning | Post-construction | 150/hr | Hourly (2-8 hrs) |
| Gardening Labour | Digging, planting | 120/hr | Hourly (2-8 hrs) |
| Painting Helper | Prep work, cleanup | 150/hr | Hourly (4-10 hrs) |
| General Labour | Any physical work | 120/hr | Hourly (1-8 hrs) |

---

## Category 6: Security Guard

| Service | Description | Price (Rs.) | Type |
|---------|-------------|-------------|------|
| Event Security | Weddings, parties | 200/hr | Hourly (4-12 hrs) |
| Property Watch | Guard home/office | 150/hr | Hourly (4-12 hrs) |
| Night Watchman | Overnight security | 180/hr | Hourly (8-12 hrs) |
| Personal Bodyguard | VIP security | 300/hr | Hourly (4-12 hrs) |
| Bouncer | Crowd control | 250/hr | Hourly (4-10 hrs) |

---

## Category 7: Ride / Transport

| Service | Description | Price (Rs.) | Type |
|---------|-------------|-------------|------|
| Bike Taxi | Two-wheeler ride | 50/trip | Fixed |
| Auto Rickshaw | Short distance | 100/trip | Fixed |
| Car Rental with Driver | Car for the day | 300/hr | Hourly (4-12 hrs) |
| Tempo/Pickup | Small goods | 400/hr | Hourly (2-8 hrs) |
| Truck with Driver | Heavy goods | 600/hr | Hourly (4-12 hrs) |

---

## Category 8: Tutor / Teacher

| Service | Description | Price (Rs.) | Type |
|---------|-------------|-------------|------|
| Primary Classes (1-5) | Basic subjects | 200/hr | Hourly (1-3 hrs) |
| Middle School (6-8) | All subjects | 250/hr | Hourly (1-3 hrs) |
| High School (9-10) | Board preparation | 300/hr | Hourly (1-3 hrs) |
| Senior Secondary (11-12) | Science/Commerce/Arts | 400/hr | Hourly (1-3 hrs) |
| Computer Classes | MS Office, Internet | 250/hr | Hourly (1-2 hrs) |
| Language Classes | English, Hindi | 200/hr | Hourly (1-2 hrs) |

---

## Category 9: Caregiver / Attendant

| Service | Description | Price (Rs.) | Type |
|---------|-------------|-------------|------|
| Elderly Care | Senior companion | 150/hr | Hourly (2-12 hrs) |
| Patient Attendant | Hospital/home care | 180/hr | Hourly (4-12 hrs) |
| Babysitter | Childcare (few hours) | 150/hr | Hourly (2-8 hrs) |
| Full Day Nanny | Complete childcare | 800/day | Fixed (8-10 hrs) |
| Night Attendant | Overnight care | 1000/night | Fixed (10-12 hrs) |
| Physiotherapy Helper | Exercise assistance | 200/hr | Hourly (1-2 hrs) |

---

## Category 10: Event Helper

| Service | Description | Price (Rs.) | Type |
|---------|-------------|-------------|------|
| Waiter/Server | Serve food & drinks | 150/hr | Hourly (4-10 hrs) |
| Event Cleanup | Post-event cleaning | 120/hr | Hourly (2-6 hrs) |
| Event Setup | Arrange furniture | 150/hr | Hourly (2-8 hrs) |
| Event Cook Helper | Assist caterers | 180/hr | Hourly (4-10 hrs) |
| Valet Parking | Park guest vehicles | 200/hr | Hourly (3-8 hrs) |
| Event Coordinator | Manage event flow | 250/hr | Hourly (4-10 hrs) |

---

## Category 11: School Pickup

| Service | Description | Price (Rs.) | Type |
|---------|-------------|-------------|------|
| Daily School Pickup | Regular pickup with OTP | 200/trip | Fixed |
| School Drop | Morning drop | 200/trip | Fixed |
| Pickup & Drop | Both services | 350/day | Fixed |
| Tuition Class Pickup | Coaching transport | 150/trip | Fixed |
| Activity Class Pickup | Sports, music transport | 150/trip | Fixed |
| Emergency Pickup | Urgent pickup | 300/trip | Fixed |

---

## Category 12: Handyman

| Service | Description | Price (Rs.) | Type |
|---------|-------------|-------------|------|
| General Handyman | Multiple small repairs | 150/hr | Hourly (1-4 hrs) |
| Furniture Assembly | IKEA, beds, cabinets | 200/hr | Hourly (1-4 hrs) |
| Wall Mounting | TVs, shelves, mirrors | 150/hr | Hourly (1-3 hrs) |
| Door/Lock Fix | Hinges, handles, locks | 150/hr | Hourly (1-2 hrs) |
| Minor Plumbing | Taps, leaks, drains | 180/hr | Hourly (1-3 hrs) |
| Minor Electrical | Switches, lights, fans | 180/hr | Hourly (1-3 hrs) |

---

## Services Summary

| Category | Services Count | Price Range (Rs.) |
|----------|----------------|-------------------|
| Driver | 6 | 150 - 500 |
| Maid/Housekeeper | 6 | 80 - 600 |
| Personal Assistant | 6 | 100 - 200 |
| Shopping Assistant | 6 | 100 - 200 |
| Labour/Helper | 6 | 120 - 180 |
| Security Guard | 5 | 150 - 300 |
| Ride/Transport | 5 | 50 - 600 |
| Tutor/Teacher | 6 | 200 - 400 |
| Caregiver/Attendant | 6 | 150 - 1000 |
| Event Helper | 6 | 120 - 250 |
| School Pickup | 6 | 150 - 350 |
| Handyman | 6 | 150 - 200 |
| **TOTAL** | **70** | **50 - 1000** |

---

# Core Features

## 1. Authentication & Onboarding

### Phone-based OTP Login
- Users register/login using mobile number
- 6-digit OTP sent via SMS
- OTP valid for 5 minutes
- No password required (phone is the identity)

### User Type Selection
- First-time users choose: Customer or Helper
- Helpers require additional verification
- Admin accounts created by system

### Profile Setup
- Name, email (optional)
- Profile photo
- Saved addresses

---

## 2. Service Discovery & Booking

### Home Screen
- Category grid with icons and images
- Popular services section
- Quick access to recent bookings
- Search functionality

### Category Browse
- Service list with prices
- Popular tags on services
- Filter by price range

### Helper Selection
- Available helpers for selected service
- Rating, experience, distance shown
- Helper bio and verification status

### Booking Confirmation
- Date and time picker
- Duration selector (for hourly services)
- Address selection (saved or new)
- Special instructions
- Price breakdown
- Apply coupon option

---

## 3. Real-time Tracking

### Live Location Tracking
- GPS tracking of helper en route
- Estimated time of arrival (ETA)
- Map view with route visualization
- Status updates (On the way, Arrived, Working)

### Technology:
- expo-location for GPS
- Periodic location updates to server
- MapView for visualization
- Web fallback for non-native platforms

---

## 4. In-App Communication

### Chat System
- Real-time messaging between customer and helper
- Text messages
- Quick replies
- Message read receipts
- Push notification for new messages

### Calling (Planned Integration)
- Direct call via Twilio
- VoIP calling option
- Call masking for privacy

### SMS Notifications (Planned)
- Booking confirmations
- Helper assignment
- Status updates
- OTP delivery

---

## 5. School Pickup Safety

### OTP Verification System
- Unique 4-digit pickup OTP generated
- Parent shares OTP with child/school
- Helper verifies OTP before pickup
- Drop OTP for safe handover
- Full audit trail

### Flow:
1. Customer books school pickup
2. System generates pickup + drop OTPs
3. Parent receives OTPs
4. Helper arrives at school
5. Child/teacher provides OTP
6. Helper verifies in app
7. Safe pickup confirmed
8. Same process for drop

---

## 6. Reviews & Ratings

### Rating System
- 1-5 star rating after job completion
- Written review optional
- Review displayed on helper profile
- Average rating calculated automatically

### Review Guidelines:
- Must complete booking to review
- One review per booking
- Cannot modify after submission

---

## 7. Saved Addresses

### Address Management
- Add unlimited addresses
- Types: Home, Work, Other
- Set default address
- Include landmarks
- Contact person for each address
- GPS coordinates stored

### Auto-Location
- Fetch current location with GPS
- Reverse geocoding for address
- Manual editing allowed

---

## 8. Booking Management

### Booking Lifecycle
```
Created → Pending → Accepted → In Progress → Completed
                 ↓
              Cancelled
```

### Customer Actions:
- View booking details
- Chat with helper
- Track helper location
- Cancel booking (with policy)
- Rate and review
- Book again
- Download invoice

### Helper Actions:
- Accept/reject request
- Start job
- Complete job
- View earnings

---

## 9. Notifications System

### Notification Types:
- **Booking**: New booking, status changes
- **Payment**: Payment confirmation, refunds
- **Promotion**: Offers, discounts
- **System**: App updates, maintenance
- **Chat**: New messages

### Delivery Methods:
- In-app notifications
- Push notifications (planned)
- SMS (planned via Twilio)
- Email (planned)

---

## 10. Help & Support

### FAQ Section
- Expandable FAQ items
- Categories: Booking, Payment, Helper, App

### Support Tickets
- Create new ticket
- Categories: Booking, Payment, Helper, App, Other
- Priority levels: Low, Medium, High, Urgent
- Status tracking: Open, In Progress, Resolved

### Contact Options:
- Phone support
- Email support
- WhatsApp support

---

# Database Schema

## Complete Table Definitions

### 1. Users Table
```sql
CREATE TABLE users (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  phone VARCHAR(15) UNIQUE NOT NULL,
  name TEXT,
  email TEXT,
  avatar TEXT,
  user_type user_type_enum DEFAULT 'customer',
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### 2. Helpers Table
```sql
CREATE TABLE helpers (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id VARCHAR(36) REFERENCES users(id),
  services JSONB DEFAULT '[]',
  bio TEXT,
  experience INTEGER DEFAULT 0,
  rating DECIMAL(2,1) DEFAULT 0.0,
  total_jobs INTEGER DEFAULT 0,
  total_earnings DECIMAL(10,2) DEFAULT 0.00,
  available_balance DECIMAL(10,2) DEFAULT 0.00,
  is_online BOOLEAN DEFAULT false,
  is_verified BOOLEAN DEFAULT false,
  verification_status verification_status_enum DEFAULT 'pending',
  latitude DECIMAL(10,8),
  longitude DECIMAL(11,8),
  address TEXT,
  city TEXT,
  price_multiplier DECIMAL(3,2) DEFAULT 1.00,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### 3. Helper Documents Table
```sql
CREATE TABLE helper_documents (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  helper_id VARCHAR(36) REFERENCES helpers(id),
  document_type TEXT NOT NULL,
  document_number TEXT,
  document_url TEXT,
  status verification_status_enum DEFAULT 'pending',
  verified_at TIMESTAMP,
  verified_by VARCHAR(36),
  rejection_reason TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 4. Bookings Table
```sql
CREATE TABLE bookings (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  customer_id VARCHAR(36) REFERENCES users(id),
  helper_id VARCHAR(36) REFERENCES helpers(id),
  service_category TEXT NOT NULL,
  service_id TEXT NOT NULL,
  service_name TEXT NOT NULL,
  duration TEXT,
  address TEXT NOT NULL,
  instructions TEXT,
  scheduled_at TIMESTAMP,
  started_at TIMESTAMP,
  completed_at TIMESTAMP,
  status booking_status_enum DEFAULT 'pending',
  base_price DECIMAL(10,2) NOT NULL,
  final_price DECIMAL(10,2) NOT NULL,
  payment_status payment_status_enum DEFAULT 'pending',
  payment_method TEXT,
  latitude DECIMAL(10,8),
  longitude DECIMAL(11,8),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### 5. Reviews Table
```sql
CREATE TABLE reviews (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id VARCHAR(36) REFERENCES bookings(id),
  customer_id VARCHAR(36) REFERENCES users(id),
  helper_id VARCHAR(36) REFERENCES helpers(id),
  rating INTEGER NOT NULL,
  comment TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 6. Transactions Table
```sql
CREATE TABLE transactions (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  helper_id VARCHAR(36) REFERENCES helpers(id),
  booking_id VARCHAR(36) REFERENCES bookings(id),
  type transaction_type_enum NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  description TEXT,
  status TEXT DEFAULT 'completed',
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 7. Chat Messages Table
```sql
CREATE TABLE chat_messages (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id VARCHAR(36) REFERENCES bookings(id),
  sender_id VARCHAR(36) REFERENCES users(id),
  receiver_id VARCHAR(36) REFERENCES users(id),
  message TEXT NOT NULL,
  message_type TEXT DEFAULT 'text',
  is_read BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 8. Helper Locations Table
```sql
CREATE TABLE helper_locations (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  helper_id VARCHAR(36) REFERENCES helpers(id),
  booking_id VARCHAR(36) REFERENCES bookings(id),
  latitude DECIMAL(10,8) NOT NULL,
  longitude DECIMAL(11,8) NOT NULL,
  heading DECIMAL(5,2),
  speed DECIMAL(5,2),
  accuracy DECIMAL(6,2),
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 9. School Pickup OTP Table
```sql
CREATE TABLE school_pickup_otp (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id VARCHAR(36) REFERENCES bookings(id),
  customer_id VARCHAR(36) REFERENCES users(id),
  helper_id VARCHAR(36) REFERENCES helpers(id),
  child_name TEXT NOT NULL,
  school_name TEXT NOT NULL,
  pickup_otp VARCHAR(6) NOT NULL,
  drop_otp VARCHAR(6),
  pickup_verified_at TIMESTAMP,
  drop_verified_at TIMESTAMP,
  status TEXT DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 10. Saved Addresses Table
```sql
CREATE TABLE saved_addresses (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id VARCHAR(36) REFERENCES users(id),
  label TEXT NOT NULL,
  address_type address_type_enum DEFAULT 'other',
  full_address TEXT NOT NULL,
  landmark TEXT,
  latitude DECIMAL(10,8),
  longitude DECIMAL(11,8),
  is_default BOOLEAN DEFAULT false,
  contact_name TEXT,
  contact_phone VARCHAR(15),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### 11. Coupons Table
```sql
CREATE TABLE coupons (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  code VARCHAR(20) UNIQUE NOT NULL,
  description TEXT,
  discount_type TEXT NOT NULL,
  discount_value DECIMAL(10,2) NOT NULL,
  min_order_value DECIMAL(10,2),
  max_discount DECIMAL(10,2),
  usage_limit INTEGER,
  used_count INTEGER DEFAULT 0,
  valid_from TIMESTAMP,
  valid_until TIMESTAMP,
  is_active BOOLEAN DEFAULT true,
  applicable_services JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 12. Referrals Table
```sql
CREATE TABLE referrals (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  referrer_id VARCHAR(36) REFERENCES users(id),
  referred_id VARCHAR(36) REFERENCES users(id),
  referral_code VARCHAR(10) UNIQUE NOT NULL,
  status TEXT DEFAULT 'pending',
  referrer_reward DECIMAL(10,2),
  referred_reward DECIMAL(10,2),
  completed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 13. Rewards Table
```sql
CREATE TABLE rewards (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id VARCHAR(36) REFERENCES users(id),
  points INTEGER DEFAULT 0,
  total_earned INTEGER DEFAULT 0,
  total_redeemed INTEGER DEFAULT 0,
  tier TEXT DEFAULT 'bronze',
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### 14. Reward History Table
```sql
CREATE TABLE reward_history (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id VARCHAR(36) REFERENCES users(id),
  points INTEGER NOT NULL,
  action TEXT NOT NULL,
  description TEXT,
  booking_id VARCHAR(36) REFERENCES bookings(id),
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 15. Support Tickets Table
```sql
CREATE TABLE support_tickets (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id VARCHAR(36) REFERENCES users(id),
  booking_id VARCHAR(36) REFERENCES bookings(id),
  subject TEXT NOT NULL,
  description TEXT NOT NULL,
  category TEXT NOT NULL,
  priority TEXT DEFAULT 'medium',
  status TEXT DEFAULT 'open',
  assigned_to VARCHAR(36),
  resolved_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### 16. Invoices Table
```sql
CREATE TABLE invoices (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id VARCHAR(36) REFERENCES bookings(id),
  customer_id VARCHAR(36) REFERENCES users(id),
  invoice_number VARCHAR(20) UNIQUE NOT NULL,
  subtotal DECIMAL(10,2) NOT NULL,
  discount DECIMAL(10,2) DEFAULT 0,
  taxes DECIMAL(10,2) DEFAULT 0,
  total DECIMAL(10,2) NOT NULL,
  coupon_code VARCHAR(20),
  payment_method TEXT,
  payment_status payment_status_enum DEFAULT 'pending',
  paid_at TIMESTAMP,
  due_date TIMESTAMP,
  notes TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 17. Notifications Table
```sql
CREATE TABLE notifications (
  id VARCHAR(36) PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id VARCHAR(36) REFERENCES users(id),
  title TEXT NOT NULL,
  message TEXT NOT NULL,
  type TEXT NOT NULL,
  data JSONB,
  is_read BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

# API Endpoints

## Authentication APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/send-otp` | Send OTP to phone number |
| POST | `/api/auth/verify-otp` | Verify OTP and login |
| POST | `/api/auth/reset-password` | Reset password flow |

## User APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/:id` | Get user profile |
| PATCH | `/api/users/:id` | Update user profile |
| PATCH | `/api/users/:id/phone` | Update phone number |
| POST | `/api/users/:id/change-password` | Change password |

## Helper APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/helpers` | List helpers (with filters) |
| GET | `/api/helpers/:id` | Get helper details |
| POST | `/api/helpers` | Create helper profile |
| PATCH | `/api/helpers/:id` | Update helper profile |
| POST | `/api/helpers/:id/verify` | Admin: Approve/reject helper |
| PATCH | `/api/helpers/:id/location` | Update helper location |
| GET | `/api/helpers/:id/location` | Get helper location |

## Document APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/helpers/:id/documents` | Get helper documents |
| POST | `/api/helpers/:id/documents` | Upload document |
| PATCH | `/api/documents/:id` | Update document status |

## Booking APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/bookings` | List bookings |
| GET | `/api/bookings/:id` | Get booking details |
| POST | `/api/bookings` | Create booking |
| PATCH | `/api/bookings/:id` | Update booking status |
| POST | `/api/bookings/:id/review` | Add review |
| GET | `/api/bookings/:id/chat` | Get chat messages |
| POST | `/api/bookings/:id/chat` | Send chat message |

## School Pickup APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/bookings/:id/school-pickup-otp` | Generate pickup OTP |
| GET | `/api/bookings/:id/school-pickup-otp` | Get pickup OTP details |
| POST | `/api/bookings/:id/verify-pickup-otp` | Verify pickup/drop OTP |

## Address APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/:id/addresses` | Get saved addresses |
| POST | `/api/users/:id/addresses` | Create new address |
| PATCH | `/api/addresses/:id` | Update address |
| DELETE | `/api/addresses/:id` | Delete address |

## Rewards APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/:id/rewards` | Get user rewards and history |
| GET | `/api/coupons/available` | List available coupons |
| POST | `/api/coupons/apply` | Apply coupon code |

## Referral APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/:id/referral` | Get referral code and stats |

## Support APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/:id/support-tickets` | Get support tickets |
| POST | `/api/support/tickets` | Create support ticket |

## Invoice APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/:id/invoices` | Get user invoices |

## Notification APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/:id/notifications` | Get notifications |
| PATCH | `/api/notifications/:id/read` | Mark notification read |
| POST | `/api/users/:id/notifications/mark-all-read` | Mark all read |

## Transaction APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/helpers/:id/transactions` | Get helper transactions |
| POST | `/api/helpers/:id/withdraw` | Request withdrawal |

## Admin APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/admin/stats` | Platform statistics |
| GET | `/api/admin/pending-verifications` | Pending helper verifications |
| GET | `/api/admin/users` | All users list |

---

# Integrations

## Current Integrations

### 1. PostgreSQL Database
- **Provider**: Replit Neon Database
- **Purpose**: Primary data storage
- **ORM**: Drizzle ORM

### 2. Expo Location
- **Purpose**: GPS and location services
- **Features**: 
  - Current location detection
  - Reverse geocoding
  - Live location tracking

## Planned Integrations

### 1. Twilio (SMS & Calling)
- **Status**: Integration identified, not implemented
- **Features**:
  - OTP delivery via SMS
  - Booking confirmations
  - Call masking between customer and helper
  - VoIP calling

### 2. Razorpay (Payments)
- **Status**: Planned
- **Features**:
  - UPI payments
  - Card payments
  - Wallet payments
  - Refund processing

### 3. Firebase Cloud Messaging
- **Status**: Planned
- **Purpose**: Push notifications
- **Features**:
  - Booking alerts
  - Chat notifications
  - Promotional notifications

### 4. Google Maps
- **Status**: Partially implemented
- **Features**:
  - Map visualization
  - Route calculation
  - Distance estimation

### 5. AWS S3 / Replit Object Storage
- **Status**: Planned
- **Purpose**: Document and image storage
- **Features**:
  - Helper document uploads
  - Profile photos
  - Invoice PDFs

---

# Payment & Billing System

## Current Implementation

### Payment Method: Cash on Delivery (COD)
- Customer pays helper directly after service
- Helper retains 85% of booking amount
- Platform commission: 15%

## Pricing Structure

### Service Pricing Types:
1. **Hourly**: Rs. X per hour (min/max hours)
2. **Fixed**: One-time fixed price
3. **Per Trip**: Charged per trip/visit
4. **Package**: Bundled services

### Price Calculation:
```
Base Price = Service Rate × Duration
Discount = Applied Coupon Value
Final Price = Base Price - Discount
Platform Commission = Final Price × 0.15
Helper Earnings = Final Price × 0.85
```

## Invoice Generation

### Invoice Contents:
- Invoice number (unique)
- Customer details
- Service details
- Duration and rate
- Subtotal
- Discount applied
- Taxes (if applicable)
- Total amount
- Payment status
- Payment method

## Transaction Types

| Type | Description |
|------|-------------|
| Earning | Helper earnings from completed jobs |
| Withdrawal | Helper withdrawal request |
| Refund | Customer refund |
| Bonus | Platform bonus to helper |

---

# Rewards & Referral System

## Reward Tiers

| Tier | Points Required | Benefits |
|------|-----------------|----------|
| Bronze | 0 - 499 | 1x point earning |
| Silver | 500 - 1999 | 1.5x point earning, early access |
| Gold | 2000 - 4999 | 2x point earning, priority support |
| Platinum | 5000+ | 2.5x point earning, exclusive deals |

## Point Earning

| Action | Points |
|--------|--------|
| Complete booking | 10 points per Rs. 100 spent |
| First booking | 50 bonus points |
| Referral signup | 100 points |
| Referred user first booking | 50 bonus points |
| Birthday bonus | 100 points |
| Review submission | 5 points |

## Point Redemption

- Points can be converted to discounts
- 100 points = Rs. 10 discount
- Minimum redemption: 100 points
- Maximum per booking: 500 points (Rs. 50)

## Referral Program

### How it works:
1. User gets unique 6-character referral code
2. Share code with friends
3. Friend signs up using code
4. Both earn rewards after first booking

### Rewards:
- Referrer: Rs. 50 cashback
- Referred: Rs. 25 discount on first booking

---

# Safety & Security Features

## Helper Verification

### Required Documents:
1. **Aadhar Card** - Government-issued ID
2. **PAN Card** - Tax identification
3. **Recent Photo** - Identity verification
4. **Address Proof** - Residence verification

### Verification Process:
1. Helper uploads documents
2. Status changes to "Submitted"
3. Admin reviews documents
4. Approve or reject with reason
5. Helper notified of status

## School Pickup Safety

### OTP Verification:
- 4-digit unique OTP for each pickup
- Separate OTP for pickup and drop
- OTP shared only with parent/guardian
- Helper must verify before handover
- Full audit trail maintained

### Safety Features:
- Child name verification
- School name confirmation
- Timestamp of verification
- Parent notification on verification

## Data Protection

- Phone numbers masked in calls (planned)
- No sharing of personal details
- Secure API endpoints
- Encrypted database connections
- Session management

---

# Admin Dashboard

## Dashboard Metrics

### Overview Cards:
- Total Users
- Total Helpers
- Total Bookings
- Platform Revenue
- Pending Verifications

### Charts (Planned):
- Daily bookings trend
- Revenue by category
- Helper performance
- Customer retention

## Admin Functions

### User Management:
- View all users
- Activate/deactivate accounts
- View user details

### Helper Management:
- View all helpers
- Approve/reject verifications
- Review documents
- Update helper status

### Booking Management:
- View all bookings
- Filter by status
- Resolve disputes

### Support Management:
- View support tickets
- Assign to agents
- Resolve tickets

---

# Deployment Guide

## Development Environment

### Requirements:
- Node.js 18+
- npm 8+
- PostgreSQL database

### Setup:
```bash
# Install dependencies
npm install

# Push database schema
npm run db:push

# Start development servers
npm run dev
```

### Workflows:
- **Start Backend**: `npm run server:dev` (Port 5000)
- **Start Frontend**: `npm run expo:dev` (Port 8081)

## Production Deployment

### Replit Deployment:
1. Push all changes
2. Ensure database migrations applied
3. Click "Deploy" or use `suggest_deploy`
4. App available at `.replit.app` domain

### Static Bundle:
- Expo generates static JS bundles
- Works through deep linking
- Compatible with Expo Go

### Environment Variables:
- `DATABASE_URL` - PostgreSQL connection
- `SESSION_SECRET` - Session encryption
- `EXPO_PUBLIC_DOMAIN` - Public domain URL

---

# Development Roadmap

## Phase 1: MVP (Completed)
- [x] User authentication (OTP)
- [x] 12 service categories with 70+ services
- [x] Booking flow
- [x] Helper verification
- [x] Basic admin dashboard
- [x] Chat system
- [x] Live tracking
- [x] School pickup OTP

## Phase 2: Enhanced Features (Completed)
- [x] Saved addresses
- [x] Rewards system
- [x] Referral program
- [x] Coupons
- [x] Support tickets
- [x] Invoices
- [x] Notifications
- [x] Settings (password, phone)

## Phase 3: Communication (In Progress)
- [ ] Twilio SMS integration
- [ ] Twilio calling integration
- [ ] Push notifications (FCM)
- [ ] Email notifications

## Phase 4: Payments (Planned)
- [ ] Razorpay integration
- [ ] UPI payments
- [ ] Wallet system
- [ ] Automatic refunds

## Phase 5: Advanced Features (Planned)
- [ ] Scheduled/recurring bookings
- [ ] Multi-language support
- [ ] Voice search
- [ ] AI-powered recommendations
- [ ] Advanced analytics

## Phase 6: Scale (Planned)
- [ ] Multi-city support
- [ ] Franchise model
- [ ] Corporate accounts
- [ ] API for partners

---

# Wireframes & User Flows

## Customer User Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Splash    │────►│   Login     │────►│  User Type  │
│   Screen    │     │  (OTP)      │     │  Selection  │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                    ┌──────────────────────────┘
                    ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Home      │────►│  Category   │────►│  Service    │
│  (Categories)│    │  Services   │     │  Detail     │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                    ┌──────────────────────────┘
                    ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Helper    │────►│  Booking    │────►│  Booking    │
│  Selection  │     │  Confirm    │     │  Success    │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                    ┌──────────────────────────┘
                    ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  My         │────►│  Booking    │────►│   Rate &    │
│  Bookings   │     │  Details    │     │   Review    │
└─────────────┘     └─────────────┘     └─────────────┘
```

## Helper User Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Register   │────►│ Verification│────►│   Upload    │
│  as Helper  │     │  Required   │     │  Documents  │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                    ┌──────────────────────────┘
                    ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Waiting    │────►│  Approved!  │────►│  Dashboard  │
│  for Review │     │  Go Online  │     │  (Earnings) │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                    ┌──────────────────────────┘
                    ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│    Job      │────►│  Accept/    │────►│  Navigate   │
│  Request    │     │  Reject     │     │  to Customer│
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                    ┌──────────────────────────┘
                    ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Start     │────►│  Complete   │────►│  Collect    │
│   Job       │     │   Job       │     │  Payment    │
└─────────────┘     └─────────────┘     └─────────────┘
```

## Screen Wireframes

### Home Screen (Customer)
```
┌────────────────────────────┐
│  EasyLife      🔔  👤      │
├────────────────────────────┤
│  ┌────────────────────┐    │
│  │   Search services  │    │
│  └────────────────────┘    │
├────────────────────────────┤
│       Service Categories    │
│  ┌─────┐  ┌─────┐  ┌─────┐ │
│  │ 🚗  │  │ 🏠  │  │ 📦  │ │
│  │Driver│  │Maid │  │PA   │ │
│  └─────┘  └─────┘  └─────┘ │
│  ┌─────┐  ┌─────┐  ┌─────┐ │
│  │ 🛒  │  │ 💪  │  │ 🔒  │ │
│  │Shop │  │Labour│  │Guard│ │
│  └─────┘  └─────┘  └─────┘ │
│  ... more categories ...   │
├────────────────────────────┤
│      Popular Services       │
│  ┌────────────────────────┐│
│  │ Personal Driver  ₹150/hr│
│  │ ⭐ 4.8  •  2km away    ││
│  └────────────────────────┘│
└────────────────────────────┘
│  🏠    📋    💬    👤      │
└────────────────────────────┘
```

### Booking Details Screen
```
┌────────────────────────────┐
│  ←  Booking Details        │
├────────────────────────────┤
│  ┌────────────────────────┐│
│  │ Status: IN PROGRESS    ││
│  │ ████████████░░░░░░░░░  ││
│  └────────────────────────┘│
├────────────────────────────┤
│  Service: Personal Driver   │
│  Date: Jan 22, 2026         │
│  Time: 10:00 AM - 2:00 PM   │
│  Duration: 4 hours          │
├────────────────────────────┤
│  Helper: Rajesh Kumar       │
│  ⭐ 4.8  •  150 jobs        │
│  📞 Call  💬 Chat  📍 Track │
├────────────────────────────┤
│  Address:                   │
│  123 Main Street, Mumbai    │
├────────────────────────────┤
│  Payment                    │
│  Subtotal:        ₹600      │
│  Discount:        -₹50      │
│  Total:           ₹550      │
│  Method: Cash on Delivery   │
├────────────────────────────┤
│  ┌────────────────────────┐│
│  │    Cancel Booking      ││
│  └────────────────────────┘│
└────────────────────────────┘
```

---

# Prompts & Development History

## Initial Prompts Given

### Project Kickoff
```
Build EasyLife Helpers - a comprehensive freelance/gig work platform 
connecting customers with helpers offering part-time services. 
Features 12 core service categories (Driver, Maid, Personal Assistant, 
Shopping Assistant, Labour, Security, Ride, Tutor, Caregiver, Event Helper, 
School Pickup, Handyman) with calendar-based scheduling, hourly bookings, 
COD payment, real-time communication (chat, video, calls), helper 
availability management, saved addresses, rewards/referrals, invoicing, 
support ticketing, and notifications.
```

### Feature Requests

1. **Services Catalog**: "Build 12 core categories with 70+ services and smart pricing"

2. **Authentication**: "Phone-based OTP login for India market"

3. **Booking System**: "Complete booking flow with scheduling, address selection, price calculation"

4. **Helper Verification**: "Document upload for Aadhar, PAN, Photo, Address proof with admin approval"

5. **Live Tracking**: "GPS tracking of helper with ETA and map visualization"

6. **Chat System**: "Real-time messaging between customer and helper"

7. **School Pickup**: "OTP verification for child safety"

8. **Rewards & Referrals**: "Multi-tier loyalty program with referral bonuses"

9. **Support System**: "FAQ, support tickets, contact options"

10. **Settings**: "Password change, phone update, notification preferences"

## What Was Built

### Phase 1 - Core Features
- React Native Expo app with Express.js backend
- PostgreSQL database with Drizzle ORM
- 12 service categories with 70+ services
- Complete booking lifecycle
- Helper verification with documents
- Admin dashboard for management

### Phase 2 - Advanced Features
- In-app chat system
- Live location tracking
- School pickup OTP verification
- Saved addresses with auto-location
- Rewards and referral system
- Coupons and discounts
- Support tickets
- Invoices and billing
- Notifications system
- Settings and account management

### Database Schema
- 17 tables created
- Relations established
- Indexes for performance

### API Layer
- 50+ REST API endpoints
- Authentication middleware
- Error handling
- Input validation

---

# Technical Specifications

## Performance Metrics

| Metric | Target |
|--------|--------|
| App Load Time | < 3 seconds |
| API Response | < 500ms |
| Location Update | Every 10 seconds |
| Chat Delivery | < 2 seconds |

## Scalability Considerations

### Database:
- Indexed queries for common operations
- Pagination for list endpoints
- Connection pooling

### Backend:
- Stateless architecture
- Horizontal scaling ready
- Rate limiting (planned)

### Frontend:
- Lazy loading screens
- Image optimization
- Query caching with TanStack Query

## Security Measures

### Authentication:
- OTP-based verification
- Session management
- Token expiration

### Data:
- Encrypted connections (HTTPS)
- No plain-text passwords
- Secure environment variables

### API:
- Input validation with Zod
- SQL injection prevention (ORM)
- XSS prevention

## Accessibility

- Screen reader compatible
- Sufficient color contrast
- Touch targets > 44px
- Error messages clear

## Internationalization (Planned)

- Multi-language support
- RTL layout support
- Currency localization
- Date/time formatting

---

# Appendix

## Glossary

| Term | Definition |
|------|------------|
| Helper | Service provider registered on the platform |
| Customer | User who books services |
| Booking | A service request from customer to helper |
| COD | Cash on Delivery payment method |
| OTP | One-Time Password for verification |
| KYC | Know Your Customer (verification process) |

## Contact & Support

For technical queries:
- Developer Documentation: This document
- API Reference: See API Endpoints section
- Support: In-app Help & Support

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | Jan 2026 | Initial release with 70+ services |

---

**End of Documentation**

*EasyLife Helpers - Making Life Easier, One Service at a Time*

---

© 2026 EasyLife Helpers. All Rights Reserved.
