# Upstream SDK changes

## purchases-ios: 5.102.1 -> 5.107.0

- Release notes: https://github.com/RevenueCat/purchases-ios/releases/tag/5.107.0
- Full diff: https://github.com/RevenueCat/purchases-ios/compare/5.102.1...5.107.0
- Protocol-relevant files changed:
```
Sources/Ads/AdTracker.swift
Sources/Ads/Events/AdEvent.swift
Sources/Ads/Events/AdEventStore.swift
Sources/Ads/RewardVerification/Networking/GetRewardVerificationStatusOperation.swift
Sources/Ads/RewardVerification/Networking/RewardVerificationStatusResponse.swift
Sources/Ads/RewardVerification/Outcome.swift
Sources/Ads/RewardVerification/Poller.swift
Sources/Ads/RewardVerification/RewardVerificationPollStatus.swift
Sources/Caching/Checksum.swift
Sources/Caching/FileRepository.swift
Sources/Checkpoints/CheckpointRuleDeliveryStore.swift
Sources/Checkpoints/DefaultCheckpointWorkflowResolver+Ad.swift
Sources/Checkpoints/ResolvedAdStep.swift
Sources/CodableExtensions/Store+Extensions.swift
Sources/CustomerCenter/CustomerCenterConfigData.swift
Sources/CustomerCenter/CustomerCenterPreviewData.swift
Sources/Diagnostics/DiagnosticsEvent.swift
Sources/Diagnostics/DiagnosticsFileHandler.swift
Sources/Diagnostics/DiagnosticsTracker.swift
Sources/Diagnostics/FileHandler.swift
Sources/Diagnostics/Networking/DiagnosticsSynchronizer.swift
Sources/Error Handling/ErrorUtils.swift
Sources/Error Handling/StoreKitError+Extensions.swift
Sources/Events/EventBatch.swift
Sources/Events/EventsManager.swift
Sources/Events/FeatureEvents/FeatureEventStore.swift
Sources/Events/FeatureEvents/Networking/FeatureEventsRequest+WorkflowEvent.swift
Sources/FoundationExtensions/Data+Extensions.swift
Sources/FoundationExtensions/String+Extensions.swift
Sources/FoundationExtensions/UIApplication+RCExtensions.swift
Sources/FoundationExtensions/URL+Extensions.swift
Sources/FoundationExtensions/UserDefaults+Extensions.swift
Sources/Identity/CustomerInfo+ActiveDates.swift
Sources/Identity/CustomerInfo.swift
Sources/Identity/CustomerInfoManager.swift
Sources/Identity/PromotionalEntitlementExpirationScheduler.swift
Sources/Identity/SubscriptionInfo.swift
Sources/Info.plist
Sources/LocalRules/CustomerInfoDimensionProvider.swift
Sources/Logging/Strings/AdsStrings.swift
```

## purchases-android: 11.1.0 -> 11.7.0

- Release notes: https://github.com/RevenueCat/purchases-android/releases/tag/11.7.0
- Full diff: https://github.com/RevenueCat/purchases-android/compare/11.1.0...11.7.0
- Protocol-relevant files changed:
```
purchases/src/main/kotlin/com/revenuecat/purchases/CustomerInfo.kt
purchases/src/main/kotlin/com/revenuecat/purchases/CustomerInfoUpdateHandler.kt
purchases/src/main/kotlin/com/revenuecat/purchases/DeviceIdentifierCollectionMode.kt
purchases/src/main/kotlin/com/revenuecat/purchases/EntitlementInfo.kt
purchases/src/main/kotlin/com/revenuecat/purchases/EntitlementInfos.kt
purchases/src/main/kotlin/com/revenuecat/purchases/Offerings.kt
purchases/src/main/kotlin/com/revenuecat/purchases/PackagePurchaseReference.kt
purchases/src/main/kotlin/com/revenuecat/purchases/PostReceiptHelper.kt
purchases/src/main/kotlin/com/revenuecat/purchases/PromotionalEntitlementExpirationScheduler.kt
purchases/src/main/kotlin/com/revenuecat/purchases/PurchasesConfiguration.kt
purchases/src/main/kotlin/com/revenuecat/purchases/PurchasesFactory.kt
purchases/src/main/kotlin/com/revenuecat/purchases/PurchasesOrchestrator.kt
purchases/src/main/kotlin/com/revenuecat/purchases/RewardVerificationPollStatus.kt
purchases/src/main/kotlin/com/revenuecat/purchases/SubscriptionInfo.kt
purchases/src/main/kotlin/com/revenuecat/purchases/ads/ConfiguredAdRewards.kt
purchases/src/main/kotlin/com/revenuecat/purchases/ads/ConfiguredAdRewardsProvider.kt
purchases/src/main/kotlin/com/revenuecat/purchases/amazon/AmazonBilling.kt
purchases/src/main/kotlin/com/revenuecat/purchases/blockstore/BlockstoreHelper.kt
purchases/src/main/kotlin/com/revenuecat/purchases/checkpoints/CheckpointEvent.kt
purchases/src/main/kotlin/com/revenuecat/purchases/checkpoints/CheckpointResolution.kt
purchases/src/main/kotlin/com/revenuecat/purchases/checkpoints/CheckpointWorkflowResolverImpl.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/Backend.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/BillingAbstract.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/Config.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/CustomerInfoFactory.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/EntitlementInfoFactories.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/HTTPClient.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/caching/DeviceCache.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/caching/PayloadFileStore.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/checkpoints/CheckpointRuleDeliveryStore.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/diagnostics/DiagnosticsEntryName.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/diagnostics/DiagnosticsSynchronizer.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/diagnostics/DiagnosticsTracker.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/events/BackendEvent.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/events/BackendStoredEvent.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/events/EventsManager.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/localrules/CustomerInfoDimensionProvider.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/localrules/LocalRulesDimensionProviders.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/networking/ETagManager.kt
purchases/src/main/kotlin/com/revenuecat/purchases/common/networking/Endpoint.kt
```

## purchases-js: 1.74.0 -> 1.80.0

- Release notes: https://github.com/RevenueCat/purchases-js/releases/tag/1.80.0
- Full diff: https://github.com/RevenueCat/purchases-js/compare/1.74.0...1.80.0
- Protocol-relevant files changed:
```
src/behavioural-events/event.ts
src/behavioural-events/events-tracker.ts
src/behavioural-events/flush-manager.ts
src/behavioural-events/paywall-event.ts
src/behavioural-events/sdk-event-context.ts
src/behavioural-events/sdk-event-helpers.ts
src/behavioural-events/sdk-events.ts
src/entities/customer-info.ts
src/entities/errors.ts
src/entities/external-purchase.ts
src/entities/flags-config.ts
src/entities/flow-event.ts
src/entities/offerings.ts
src/entities/paywall-listener.ts
src/entities/virtual-currencies.ts
src/entities/virtual-currency.ts
src/external/external-purchases-service.ts
src/helpers/browser-globals.ts
src/helpers/constants.ts
src/helpers/decorators.ts
src/helpers/discount-breakdown-helper.ts
src/helpers/in-memory-cache.ts
src/helpers/offerings-parser.ts
src/helpers/paywall-discount-helpers.ts
src/helpers/paywall-offer-helpers.ts
src/helpers/paywall-package-info-helpers.ts
src/helpers/paywall-period-helpers.ts
src/helpers/paywall-price-helpers.ts
src/helpers/paywall-variables-helpers.ts
src/helpers/price-labels.ts
src/helpers/purchase-operation-helper.ts
src/helpers/simulated-store-post-receipt-helper.ts
src/helpers/simulated-store-purchase-helper.ts
src/helpers/uuid-helper.ts
src/main.ts
src/networking/backend.ts
src/networking/endpoints.ts
src/networking/http-client.ts
src/networking/responses/branding-response.ts
src/networking/responses/checkout-start-response.ts
```

