# 3.2.2 (Aug 19, 2024)

## Breaking Changes

- Android: Bumped Android compile sdk to 34
- Android: Bumped Kotlin dependency to 1.8.20

## Enhancements
- Support new analytics events including for video metadata
- Improve the sample app

## Updated Native SDK Dependencies

- Apple SDK v3.2.2- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#322-aug-7-2024)
- Android SDK v3.2.2- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#322-aug-8-2024)

# 3.1.1 (Nov 8, 2023)

# Changelog

## Bug Fixes
- Update sample app with additional improvements for `NamiPaywallManager.buySkuComplete`

## Enhancements
- Support the following methods in NamiCustomerManager

  - setCustomerAttribute
  - getCustomerAttribute
  - clearCustomerAttribute
  - clearAllCustomerAttributes

# 3.1.0 (Nov 6, 2023)

# Changelog

- Update bridge to support Apple SDk 3.1.17 and Android SDK 3.1.17

## Bug Fixes
- Fix compile time errors for Android and iOS

## Enhancements
- Add `NamiPaywallEvent` for paywall action callback
- Implement `NamiPaywallManager.buySkuComplete`
- Implement `NamiPaywallManager.buySkuCancel`
- Add url support for `NamiCampaignManager.launch`
- Add Sample app example for deeplinks using url style of NamiCampaignManager.launch
- Add url style of `NamiCampaignManager.isCampaignAvailable`
- Add `NamiPurchaseSuccessGoogle`
- Demonstrate use of `NamiPaywallManager.registerBuySkuHandler` and `NamiPaywallManager.buySkuComplete` and `NamiPaywallManager.buySkuCancel` to sample app.

# v3.0.9 (May 15, 2023)

## Changelog

Updates Nami Flutter to the 3.0.9 native Apple and Android SDKs

- Apple SDK v3.0.9 - [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Releases)
- Android SDK v3.0.9 - [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Releases)
