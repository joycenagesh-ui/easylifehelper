# EasyLife Helpers - Design Guidelines

## Brand Identity

**Purpose**: EasyLife Helpers connects customers with verified local service providers in real-time. It solves the trust and availability problem in India's unorganized service sector.

**Aesthetic Direction**: **Bold/striking with organic warmth**
- High-contrast orange (#F36B21) against deep navy (#1E3A5F) for urgency and trust
- Generous whitespace with rounded, approachable components
- Human-centric photography showing real helpers at work
- The memorable element: **Dual-personality interface** - the app literally transforms based on user type (customer vs helper), with distinct color accents for each mode

**Differentiation**: Unlike generic service apps, EasyLife celebrates the helper. Large profile photos, prominent ratings, and warm micro-interactions make helpers feel valued, not commoditized.

## Navigation Architecture

**Root Navigation**: Tab Navigation (5 tabs for customers, 4 tabs for helpers)

**Customer Mode Tabs**:
1. Home (house icon)
2. Bookings (calendar icon)
3. Book Service (center floating action button, plus icon)
4. Inbox (chat icon)
5. Profile (user icon)

**Helper Mode Tabs**:
1. Dashboard (grid icon)
2. Jobs (briefcase icon)
3. Earnings (rupee icon)
4. Profile (user icon)

**Initial Flow**: 
- Splash → Phone Login (OTP) → User Type Selection (modal) → Respective Home Screen

## Screen-by-Screen Specifications

### Authentication Screens

**Splash Screen**
- Full-screen gradient (orange to navy diagonal)
- Centered logo (splash-icon.png)
- Tagline: "Your City, Your Helper, On-Demand"
- No safe area insets needed

**Phone Login**
- White background
- Transparent header, no navigation buttons
- Top inset: insets.top + Spacing.xl
- Bottom inset: insets.bottom + Spacing.xl
- Scrollable form view
- Components: Phone input field, "Send OTP" button, Google Sign-In button, Apple Sign-In button
- Footer: "By continuing, you agree to Terms & Privacy Policy"

**OTP Verification**
- Same layout as Phone Login
- 6-digit OTP input boxes (individual squares)
- "Resend OTP" link below
- Auto-submit on 6th digit

**User Type Selection** (Modal)
- Semi-transparent dark overlay
- Centered card with rounded corners
- Two large option cards:
  - "I need help" (customer) - orange accent
  - "I want to help" (helper) - green accent (#2ECC71)
- Each card shows icon, title, subtitle
- Dismiss on selection

### Customer Screens

**Home Screen**
- Transparent header with location dropdown (left) and bell icon (right)
- Top inset: headerHeight + Spacing.xl
- Bottom inset: tabBarHeight + Spacing.xl
- Scrollable content:
  - Search bar with "What do you need?" placeholder
  - Service category grid (4 columns)
  - "Popular Near You" section (horizontal scroll of helper cards)
  - Recent bookings list
- Empty state: empty-home.png with "No recent bookings"

**Service Category Grid**
- Each category: square card with icon, name, starting price
- Icons: Feather icons, no emojis
- Subtle shadow on cards (shadowOffset: {width: 0, height: 2}, shadowOpacity: 0.10, shadowRadius: 2)

**Service Details** (Stack modal)
- Custom header with back button (left), service name (center)
- Content: Service description, pricing tiers (10min/30min/1hr), duration selector
- Floating "Find Helpers" button at bottom with shadow
- Bottom inset: insets.bottom + Spacing.xl

**Helper Selection** (Stack modal)
- List of available helpers
- Each card: Large circular photo, name, rating stars, distance, price, "Book Now" button
- Empty state: empty-helpers.png with "No helpers available nearby"

**Booking Confirmation** (Stack modal)
- Form view (scrollable)
- Header with "Confirm Booking" title, cancel (left)
- Fields: Date/time picker, address, special instructions
- Price breakdown card
- Payment method selector
- "Confirm & Pay" button in header (right)

**Active Booking** (Stack modal)
- Full-screen map view showing helper location (Mapbox)
- Overlay card at bottom (draggable) showing:
  - Helper info with circular photo
  - Status timeline (Accepted → On the way → Arrived → In Progress → Completed)
  - Call/Chat buttons
  - "Cancel Booking" link (red)
- Bottom inset: insets.bottom + Spacing.xl

**Bookings Screen** (Tab)
- Default header with "Bookings" title
- Segmented control: Upcoming | Completed | Cancelled
- List view of booking cards
- Empty state varies by segment: empty-bookings.png

### Helper Screens

**Helper Registration** (First-time flow)
- Multi-step form (5 steps)
- Progress indicator at top
- Steps: Personal Info → Services → Documents → Bank Details → Review
- Submit button appears on final step
- Non-dismissible until complete

**Helper Dashboard** (Tab)
- Card-based layout
- Stats cards: Today's Earnings, Active Jobs, Rating
- "Go Online/Offline" toggle (prominent, green/gray)
- Recent job requests list
- Empty state: empty-jobs.png with "No job requests yet"

**Job Requests** (Stack modal)
- List of pending requests
- Each card: Customer info, service, location, price, "Accept"/"Reject" buttons
- Real-time updates (Supabase Realtime)

**Active Job Detail** (Stack modal)
- Customer info card
- Map with directions
- Status action buttons: "I'm on the way" → "I've arrived" → "Start job" → "Complete job"
- Bottom inset: insets.bottom + Spacing.xl

**Earnings** (Tab)
- Available balance card (large, prominent)
- "Withdraw" button with shadow
- Transaction history list
- Filter: Today | This Week | This Month
- Empty state: empty-earnings.png

### Shared Screens

**Profile**
- Scrollable view
- Large circular avatar at top (150x150)
- Name, phone, email fields
- "Edit Profile" button
- Settings list: Notifications, Language, Help, Terms, Privacy, Log Out
- "Delete Account" nested under Settings → Account

**Inbox** (Tab)
- Chat list with search bar in header
- Each row: Avatar, name, last message preview, timestamp
- Empty state: empty-inbox.png

**Wallet**
- Balance card
- Add Money button
- Transaction history
- Payment methods management

## Color Palette

**Primary**: #F36B21 (Vibrant Orange) - CTAs, primary actions
**Secondary**: #1E3A5F (Deep Navy) - Headers, text
**Success**: #2ECC71 (Green) - Helper mode accent, confirmations
**Warning**: #F39C12 (Amber) - Pending states
**Error**: #E74C3C (Red) - Cancellations, errors

**Backgrounds**:
- Light: #FFFFFF
- Surface: #F8F9FA
- Overlay: rgba(30, 58, 95, 0.6)

**Text**:
- Primary: #2C3E50
- Secondary: #7F8C8D
- Disabled: #BDC3C7

**Borders**: #E1E8ED

## Typography

**Font**: Nunito (Google Font) for friendly, approachable feel
- Headings: Nunito Bold
- Body: Nunito Regular
- Buttons: Nunito SemiBold

**Type Scale**:
- XXL: 32px (Page titles)
- XL: 24px (Section headers)
- L: 20px (Card titles)
- M: 16px (Body text)
- S: 14px (Captions)
- XS: 12px (Labels)

## Visual Design

- All buttons use subtle shadow when floating
- Cards have 12px border radius
- Input fields have 8px border radius
- Tab bar icons use Feather icon set
- Active tab: primary color, Inactive: secondary at 50% opacity
- Loading states: Orange spinner on white overlay
- Success animations: Green checkmark with scale bounce

## Assets to Generate

**App Branding**:
- icon.png - Orange toolbox with navy handle on white background (1024x1024) - **WHERE USED**: Device home screen
- splash-icon.png - Same as icon.png but larger (2048x2048) - **WHERE USED**: Splash screen

**Empty States**:
- empty-home.png - Illustration of person relaxing in chair, orange accents - **WHERE USED**: Home screen when no recent bookings
- empty-bookings.png - Calendar with checkmark, navy/orange colors - **WHERE USED**: Bookings tab when list is empty
- empty-helpers.png - Map pin with search icon, orange - **WHERE USED**: Helper selection when no helpers available
- empty-jobs.png - Empty briefcase illustration - **WHERE USED**: Helper dashboard with no jobs
- empty-earnings.png - Wallet with coins, green accent - **WHERE USED**: Earnings screen with no transactions
- empty-inbox.png - Chat bubble with three dots - **WHERE USED**: Inbox with no conversations

**User Avatars** (Preset options):
- avatar-customer-1.png through avatar-customer-3.png - Diverse, friendly faces
- avatar-helper-1.png through avatar-helper-3.png - People in work attire

**Onboarding** (if time permits):
- onboarding-1.png - Customer booking service illustration
- onboarding-2.png - Helper accepting job illustration
- onboarding-3.png - Secure payment illustration

All illustrations should use flat design style with primary orange, navy, and white color scheme. Avoid gradients except for splash screen background.