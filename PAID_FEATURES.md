# How Paid Features Work in Unstoppable Wallet

## Overview

Unstoppable Wallet uses **Apple StoreKit 2** for in-app purchases and subscriptions. The app offers both **one-time lifetime purchases** and **recurring subscriptions** (monthly/annual) to unlock premium features.

## Purchase Types

### 1. **Lifetime Purchase** (One-time)
- Product ID: `premium_lifetime`
- Price: $1,999.90 (as configured in StoreKit)
- Type: Non-consumable
- Never expires

### 2. **Monthly Subscription**
- Product ID: `premium_1m`
- Price: $11.99/month
- Type: Auto-renewing subscription
- **7-day free trial** (introductory offer)
- Family shareable

### 3. **Annual Subscription**
- Product ID: `premium_1y`
- Price: $99.99/year
- Type: Auto-renewing subscription
- **7-day free trial** (introductory offer)
- Not family shareable

### Promotional Offers
- **PROMO15**: $6.99 for first month
- **PROMO50**: $5.99 for first month (pay upfront)

## Premium Features

When a user has an active purchase (lifetime or subscription), they get access to **all** premium features:

1. **Token Insights** (`token_insights`)
   - Top 100/250 token lists with advanced analytics
   - Market vaults and DeFi staking opportunities

2. **Advanced Search** (`advanced_search`)
   - Multi-parameter filtering for tokens
   - Filter by volume, blockchain, market cap, trends, etc.

3. **Trade Signals** (`trade_signals`)
   - Real-time market trend alerts
   - Technical analysis-driven notifications

4. **Duress Mode** (`duress_mode`)
   - Create hidden backup wallets with separate PINs
   - Security feature for high-risk situations

5. **Address Phishing Protection** (`address_phishing`)
   - Automatic scanning of recipient addresses
   - Protection against phishing attacks

6. **Address Checker** (`address_checker`)
   - Blacklist checking against high-risk databases
   - Sanctions and fraud detection

7. **VIP Support** (`vip_support`)
   - Direct access to wallet team for technical support
   - VIP group access
   - MEV protection for swaps

## Architecture

### Core Components

#### 1. **PurchaseManager** (`Core/Managers/PurchaseManager.swift`)
- Manages all StoreKit interactions
- Tracks active purchases and subscriptions
- Handles transaction verification
- Manages introductory offers and trial periods
- Provides feature activation status

**Key Methods:**
- `loadProducts()` - Fetches available products from App Store
- `loadPurchases()` - Loads current entitlements
- `purchase(product:)` - Initiates purchase flow
- `restorePurchases()` - Restores previous purchases
- `activated(_:)` - Checks if a specific premium feature is active
- `hasActivePurchase` - Boolean indicating if user has any active purchase

#### 2. **SubscriptionManager** (`Core/Managers/SubscriptionManager.swift`)
- Manages authentication tokens for premium API access
- Currently set to always authenticate (for development/testing)
- Handles token invalidation on subscription expiry

#### 3. **ActivateSubscriptionService** (`Modules/ActivateSubscription/ActivateSubscriptionService.swift`)
- Links App Store purchases to wallet addresses
- Requires user to sign a message with their Ethereum wallet
- Authenticates subscription with backend API
- Enables server-side premium features

## How Feature Gating Works

### Feature Check Pattern

Features are gated using the `PurchaseManager.activated(_:)` method:

```swift
if Core.shared.purchaseManager.activated(.tokenInsights) {
    // Show premium feature
} else {
    // Show upgrade prompt
}
```

### Coordinator Pattern

The app uses a `Coordinator` pattern to handle premium feature access:

```swift
Coordinator.shared.performAfterPurchase(
    premiumFeature: .tokenInsights,
    page: .market,
    trigger: .vaults
) {
    // Execute feature after purchase
}
```

This automatically:
1. Checks if feature is activated
2. If not, shows purchase screen
3. After purchase, executes the feature
4. Tracks analytics events

### Examples in Codebase

**Market Vaults:**
```swift
premiumEnabled = purchaseManager.activated(.tokenInsights)
```

**Advanced Search:**
```swift
advancedSearchEnabled = purchaseManager.activated(.advancedSearch)
```

**Address Checker:**
```swift
activated = purchaseManager.activated(.addressChecker)
```

**MEV Protection (Swaps):**
```swift
if Core.shared.purchaseManager.activated(.vipSupport) {
    // Enable MEV protection
}
```

## Purchase Flow

1. **User taps premium feature** → Feature check fails
2. **Purchase screen shown** → `PurchasesView` displayed
3. **User selects plan** → Monthly, Annual, or Lifetime
4. **StoreKit purchase initiated** → `PurchaseManager.purchase(product:)`
5. **Transaction verified** → StoreKit verifies with Apple
6. **Entitlements updated** → `activeFeatures` array populated
7. **Feature unlocked** → User can now access premium features

## Subscription Activation Flow

For server-side features (like MarketKit premium APIs):

1. **User purchases subscription** → App Store transaction completed
2. **User navigates to activation** → Settings → Activate Subscription
3. **Service fetches subscriptions** → Checks wallet addresses against backend
4. **Message signing required** → User signs authentication message
5. **Token received** → Backend returns auth token
6. **Token stored** → `SubscriptionManager` stores token
7. **API access enabled** → Premium MarketKit features unlocked

## Trial Period Logic

The app tracks whether users have used their free trial:

- Checks transaction history for introductory offers
- If trial was used before, no trial available for new subscriptions
- Tracks per subscription type (monthly vs annual)
- Uses `Transaction.all` to check historical usage

## Development/Testing

### Emulation Mode

For development, purchases can be emulated via `LocalStorage`:

```swift
localStorage.emulatePurchase = true
localStorage.purchase = PurchaseData(...)
```

This allows testing premium features without actual App Store purchases.

### StoreKit Configuration

The project includes `Unstoppable.storekit` for local testing:
- Configured with test products
- Prices and offers defined
- Can test purchase flows in Xcode

## Purchase States

The app tracks several purchase-related states:

- **`activePurchase`** - Current valid purchase (lifetime or non-expired subscription)
- **`hasActivePurchase`** - Boolean convenience property
- **`activeFeatures`** - Array of all enabled premium features
- **`introductoryOfferType`** - Type of available intro offer (trial, discount, none)

## Subscription Management

Users can:
- **Restore purchases** - Via Settings or purchase screen
- **Manage subscriptions** - Opens App Store subscription management
- **View subscription status** - In Settings → Subscription Info
- **Cancel subscriptions** - Through App Store (not in-app)

## Important Notes

1. **All-or-Nothing Model**: When a user has an active purchase, they get access to ALL premium features, not individual features.

2. **Server-Side Features**: Some features (like MarketKit premium APIs) require additional activation via wallet signature.

3. **Family Sharing**: Monthly subscriptions support family sharing, but lifetime and annual do not.

4. **Expiration Handling**: Subscriptions automatically check expiration dates and disable features when expired.

5. **Transaction Verification**: All transactions are verified through StoreKit's cryptographic verification system.

## Files to Review

- `Core/Managers/PurchaseManager.swift` - Main purchase logic
- `Core/Managers/SubscriptionManager.swift` - Auth token management
- `Modules/Purchases/` - Purchase UI and flows
- `Modules/ActivateSubscription/` - Wallet-based activation
- `Unstoppable.storekit` - StoreKit configuration
- `Coordinator.swift` - Feature gating helpers

