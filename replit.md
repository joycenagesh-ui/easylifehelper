# EasyLife Helpers

## Overview
EasyLife Helpers is a comprehensive 2-in-1 mobile app connecting customers with verified local service providers (helpers) in India. The app features 250+ services across 23 categories with complete helper verification, admin management, and production-ready features.

**User Types:**
1. **Customers** - Browse 250+ services, book verified helpers, track bookings, manage payments
2. **Helpers** - Receive job requests, complete verification, manage availability, track earnings
3. **Admins** - Manage helper verifications, view analytics, oversee platform operations

## Tech Stack
- **Frontend**: React Native with Expo (SDK 53)
- **Backend**: Express.js with TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Navigation**: React Navigation 7+ (nested tab and stack navigators)
- **State Management**: React Context + TanStack Query for API calls
- **Styling**: Custom theme with Nunito font family, iOS liquid glass design

## Project Structure
```
├── client/                    # Expo React Native app
│   ├── App.tsx               # Root component with providers
│   ├── components/           # Reusable UI components
│   │   ├── BookingCard.tsx, Button.tsx, Card.tsx
│   │   ├── EmptyState.tsx, ErrorBoundary.tsx
│   │   ├── HelperCard.tsx, JobRequestCard.tsx
│   │   ├── OnlineToggle.tsx, ServiceCard.tsx
│   │   ├── StatsCard.tsx, ThemedText.tsx
│   │   └── ThemedView.tsx
│   ├── constants/
│   │   ├── services.ts       # 250+ services in 23 categories
│   │   └── theme.ts          # Design tokens
│   ├── contexts/
│   │   └── AuthContext.tsx   # Auth state management
│   ├── hooks/                # Custom hooks
│   ├── lib/
│   │   ├── query-client.ts   # TanStack Query setup
│   │   └── storage.ts        # Local storage utilities
│   ├── navigation/
│   │   ├── CustomerTabNavigator.tsx
│   │   ├── HelperTabNavigator.tsx
│   │   └── RootStackNavigator.tsx
│   └── screens/
│       ├── SplashScreen.tsx, LoginScreen.tsx
│       ├── UserTypeSelectionScreen.tsx, ProfileScreen.tsx
│       ├── customer/         # Customer screens
│       │   ├── CustomerHomeScreen.tsx
│       │   ├── CategoryServicesScreen.tsx
│       │   ├── ServiceDetailScreen.tsx
│       │   ├── HelperSelectionScreen.tsx
│       │   ├── BookingConfirmScreen.tsx
│       │   └── BookingsScreen.tsx
│       ├── helper/           # Helper screens
│       │   ├── HelperDashboardScreen.tsx
│       │   ├── HelperJobsScreen.tsx
│       │   ├── HelperEarningsScreen.tsx
│       │   └── HelperVerificationScreen.tsx
│       └── admin/            # Admin screens
│           └── AdminDashboardScreen.tsx
├── server/                   # Express backend
│   ├── index.ts             # Server entry point
│   ├── routes.ts            # API routes
│   └── storage.ts           # Database operations
└── shared/
    └── schema.ts            # Drizzle ORM schema
```

## Database Schema

### Tables
- **users** - User accounts with phone, name, profile info
- **helpers** - Helper profiles with services, verification status, ratings
- **helper_documents** - Document uploads for verification (Aadhar, PAN, photo, etc.)
- **bookings** - Service bookings with status tracking
- **reviews** - Customer reviews and ratings
- **transactions** - Helper earnings and withdrawals
- **otp_codes** - Phone verification codes
- **admin_settings** - Platform configuration

### Key Enums
- `user_type`: customer, helper, admin
- `verification_status`: pending, submitted, under_review, approved, rejected
- `booking_status`: pending, accepted, in_progress, completed, cancelled
- `payment_status`: pending, paid, refunded, failed
- `transaction_type`: earning, withdrawal, bonus, refund

## Service Categories (23)
1. Home Cleaning (12 services)
2. Plumbing (11 services)
3. Electrical (12 services)
4. Carpentry (10 services)
5. Painting (9 services)
6. Appliance Repair (12 services)
7. Pest Control (10 services)
8. Home Helper (10 services)
9. Moving & Packing (8 services)
10. Beauty & Wellness (12 services)
11. Delivery (9 services)
12. Vehicle Care (10 services)
13. Events (11 services)
14. Education (11 services)
15. Health & Medical (10 services)
16. Construction (12 services)
17. Security (8 services)
18. Tech Support (11 services)
19. Legal & Documents (9 services)
20. Religious (8 services)
21. Agriculture (10 services)
22. Errand Services (9 services)
23. Daily Labour (10 services)

**Total: 250+ individual services**

## API Endpoints

### Authentication
- `POST /api/auth/send-otp` - Send OTP to phone
- `POST /api/auth/verify-otp` - Verify OTP and login

### Users
- `GET /api/users/:id` - Get user profile
- `PATCH /api/users/:id` - Update user profile

### Helpers
- `GET /api/helpers` - List helpers (with filters)
- `GET /api/helpers/:id` - Get helper details
- `POST /api/helpers` - Create helper profile
- `PATCH /api/helpers/:id` - Update helper profile
- `POST /api/helpers/:id/verify` - Approve/reject helper

### Documents
- `GET /api/helpers/:id/documents` - Get helper documents
- `POST /api/helpers/:id/documents` - Upload document
- `PATCH /api/documents/:id` - Update document status

### Bookings
- `GET /api/bookings` - List bookings
- `GET /api/bookings/:id` - Get booking details
- `POST /api/bookings` - Create booking
- `PATCH /api/bookings/:id` - Update booking status
- `POST /api/bookings/:id/review` - Add review

### Transactions
- `GET /api/helpers/:id/transactions` - Get helper transactions
- `POST /api/helpers/:id/withdraw` - Request withdrawal

### Admin
- `GET /api/admin/stats` - Platform statistics
- `GET /api/admin/pending-verifications` - Pending helper verifications
- `GET /api/admin/users` - All users/helpers

## Helper Verification Flow
Required documents:
1. Aadhar Card (Government ID)
2. PAN Card (Tax verification)
3. Profile Photo (Recent photograph)
4. Address Proof (Utility bill, bank statement)

Optional documents:
5. Police Verification Certificate
6. Skill Certificate

Status flow: pending → submitted → under_review → approved/rejected

## Design System

### Colors
- **Primary**: #F36B21 (Vibrant Orange)
- **Secondary**: #1E3A5F (Deep Navy)
- **Success**: #2ECC71 (Green - Helper accent)
- **Warning**: #F39C12 (Amber)
- **Error**: #E74C3C (Red)

### Typography
- Font Family: Nunito (Google Fonts)
- Weights: Regular (400), SemiBold (600), Bold (700)

### Spacing Scale
xs: 4, sm: 8, md: 12, lg: 16, xl: 20, 2xl: 24, 3xl: 32, 4xl: 40

## Running the App

### Development
```bash
# Start both frontend and backend
npm run dev

# Or individually:
npm run expo:dev    # Start Expo (port 8081)
npm run server:dev  # Start Express (port 5000)
```

### Database
```bash
npm run db:push     # Push schema changes
npm run db:studio   # Open Drizzle Studio
```

### Testing on Device
Scan the QR code from Expo with:
- Expo Go app (Android/iOS)
- Camera app (iOS)

## Platform Commission
- 15% platform fee on completed bookings
- Helper receives 85% of booking amount
- Revenue tracked in admin dashboard

## Recent Changes (February 2026)
- **New: Admin Login System** - Secure admin signup/login with secret key protection (ADMIN_SECRET_KEY env var)
- **New: AdminLoginScreen** - Dedicated admin portal login with email/password authentication
- **New: Object Storage Integration** - Real document uploads using Replit Object Storage with presigned URLs
- **Enhanced: Document Uploads** - Helper verification now uploads to cloud storage with fallback to base64
- **New: Admin API Endpoints** - Complete backend: all-users, all-helpers, all-bookings, all-documents, all-transactions
- **Enhanced: Admin Dashboard** - Now fetches real data from 6 API endpoints instead of static data
- **New: Auto Location Fetch** - Automatically fetches current address on login for customers and helpers
- **New: Multi-Service Selection** - Helpers can now select multiple services with easy multi-select UI
- **New: Other Services Option** - Helpers can add custom services not in the predefined list
- **New: HelperServicesScreen** - Comprehensive service selection screen with category grouping
- **Enhanced: Admin Dashboard** - Added 9 tabs: Overview, Analytics, Users, Helpers, Bookings, Documents, Services, Transactions, Settings
- **New: Admin Analytics Tab** - Revenue breakdown, booking status charts, helper verification stats
- **New: Admin Services Tab** - Manage service categories, pricing, and quick actions
- **New: Google Login** - OAuth 2.0 with server-side token verification
- **New: Email Login** - Email/password authentication option
- **New: Guest Mode** - Browse app without authentication
- **Enhanced: Helper Verification** - Auto-creates helper profile on first access
- **New: Razorpay Payment Integration** - Payment order creation with pending verification flow
- **New: Loyalty Points System** - Earn/redeem points, tier progression (bronze/silver/gold/platinum)
- Added loyaltyPoints, loyaltyTransactions, redeemableRewards tables
- Loyalty API endpoints with user validation and security checks
- Payment flow now keeps status "pending" until server-side verification
- Google auth now verifies access tokens server-side for security

## Previous Changes (January 2026)
- **New: Continue as Guest** - Users can browse the app without OTP verification
- Added guest user session management with isGuest flag
- Enhanced admin dashboard with 7 tabs (Overview, Users, Helpers, Bookings, Documents, Transactions, Settings)
- Added push notification system with Expo
- Added user ban/unban functionality for admins
- Added broadcast notification feature for platform-wide announcements
- Database schema updated with pushToken and isBanned fields on users table

### Previous Updates
- Expanded from 8 to 260+ services across 24 categories (added School Pickup)
- Implemented PostgreSQL database with Drizzle ORM
- Added complete helper verification flow with document uploads
- Created admin dashboard with analytics and helper approvals
- Built category services browsing with search
- Added earnings tracking with 15% platform commission
- Implemented dual-mode profile with role switching
- **New: ChatScreen** - Real-time in-app messaging between customers and helpers
- **New: LiveTrackingScreen** - GPS tracking of helper location with ETA (native) / fallback UI (web)
- **New: SchoolPickupScreen** - OTP verification system for child safety during school pickup
- Added 4 new database tables: chat_messages, helper_locations, school_pickup_otp, scheduled_bookings
- Implemented smart pricing system (fixed/hourly/per_unit/package pricing types)
- Category cards now use real stock images with gradient overlays
- **New: Location Selector** - Added 20 Indian cities (Hyderabad, Bangalore, Mumbai, Delhi, Chennai, etc.)
- **New: AllCategoriesScreen** - Full list of all 12 service categories with search
- **New: Real Category Images** - Stock photos for Driver, Maid, Assistant, Shopping, Labour, Security, Ride, Tutor, Caregiver, Events, School Pickup, Handyman
- Updated logo across SplashScreen, LoginScreen, and CustomerHomeScreen
- Fixed bottom navigation padding for Samsung phones (proper safe area insets)
