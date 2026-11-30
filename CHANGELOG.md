# Changelog - Hyvä compatibility module for Payplug payments

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [4.2.0](https://github.com/payplug/magento-hyva-checkout/releases/tag/v4.2.0) - 2026-11-30

### Main feature
- Add Payplug module 4.9.0 version support
- Replace the Oney simulation with the new hosted Oney widget on the checkout payment step (MAG-837)

### Added
- Add hosted Oney widget to the Oney payment methods, relying on the Payplug module Oney ViewModel, with eligibility errors refreshed on address, shipping method and coupon changes (MAG-837) [#8137a77f](https://github.com/payplug/magento-hyva-checkout/commit/8137a77f898881b14ef87dba40b118681f1d7e01)
- Add Cartes Bancaires network to Apple Pay when the device supports Apple Pay JS API version 14 (MAG-835) [#b9e38f92](https://github.com/payplug/magento-hyva-checkout/commit/b9e38f9255eafc7eb4db0b277ba1b3edcb55ce33)

### Modified
- Change Bancontact icon size and alt text to match the new horizontal Bancontact Card logo (MAG-785) [#4c687d99](https://github.com/payplug/magento-hyva-checkout/commit/4c687d99fcf38b9174501669de03e222f8d89cc1)

### Fixed
- Fix Apple Pay availability and session handling: hide the method on unsupported devices, use the merchant country code, redirect to the cancel page when an Apple Pay request fails, refresh on shipping method, shipping address and coupon changes (MAG-835) [#b9e38f92](https://github.com/payplug/magento-hyva-checkout/commit/b9e38f9255eafc7eb4db0b277ba1b3edcb55ce33)
- Fix Apple Pay place order flow: start the Apple Pay session from the Hyvä place order button, show an error message when Apple Pay is not available on the device, refresh on billing address changes (MAG-836) [#325029b8](https://github.com/payplug/magento-hyva-checkout/commit/325029b81367466d6c5a296a56b6ea8eded08703)
- Fix Apple Pay cancel redirects by adding the form key, so the order is canceled, the cart restored and the error message displayed (MAG-830) [#3527448e](https://github.com/payplug/magento-hyva-checkout/commit/3527448e6140400a457b1e3163f355b02d2f45f9)
- Fix standard payment cancel redirects (Hosted Fields and integrated) on technical errors by adding the form key, and use the redirect URL returned on payment creation error when provided (MAG-838) [#cf8f8e44](https://github.com/payplug/magento-hyva-checkout/commit/cf8f8e44383aab5f9157dd243a7918eacce1fa6e)

### Removed
- Remove the legacy Oney simulation block and popin from the checkout payment step (MAG-837) [#8137a77f](https://github.com/payplug/magento-hyva-checkout/commit/8137a77f898881b14ef87dba40b118681f1d7e01)
- Remove the dedicated Apple Pay button and its Tailwind styles from the checkout payment step (MAG-836) [#325029b8](https://github.com/payplug/magento-hyva-checkout/commit/325029b81367466d6c5a296a56b6ea8eded08703)

**[View diff](https://github.com/payplug/magento-hyva-checkout/compare/v4.1.0...v4.2.0)**

## [4.1.0](https://github.com/payplug/magento-hyva-checkout/releases/tag/v4.1.0) - 2026-09-28

### Main feature
- Add Hosted Fields payment mode (MAG-636)

### Added
- Add Hosted Fields payment mode (MAG-636) [#5135fb44](https://github.com/payplug/magento-hyva-checkout/commit/5135fb447b214765fb1fd7adde785f661a80a3e4)

### Fixed
- Fix Apple Pay transaction update when the Hyvä Theme module is not installed, by using the Payplug module endpoint (MAG-823) [#c09099af](https://github.com/payplug/magento-hyva-checkout/commit/c09099afb527ae62127ea8365428ff581761230f)
- Fix undefined `payment` array key warning on checkout when the Payplug standard payment method is unavailable (MAG-824) [#079b3728](https://github.com/payplug/magento-hyva-checkout/commit/079b3728ca5a98e47349348be29bc43b5c28f0e7)
- Fix sandbox mode support for integrated payment method (MAG-826) [#4d5bf120](https://github.com/payplug/magento-hyva-checkout/commit/4d5bf1205dfb2681a344ff6119bb278e6493e73b)
- Fix place order validation with Terms and Conditions enabled (MAG-827) [#72737cad](https://github.com/payplug/magento-hyva-checkout/commit/72737cad78ccd5fb073f829a912802bff3d7929b)
- Fix conditional rendering for Payment form in template and JS (MAG-831) [#f9b3e633](https://github.com/payplug/magento-hyva-checkout/commit/f9b3e6333b483f36be17d7525bf0a1fd49d1ed83)

### Removed
- Remove unused `hyva_checkout_payplug` frontend route declaration (MAG-823) [#c09099af](https://github.com/payplug/magento-hyva-checkout/commit/c09099afb527ae62127ea8365428ff581761230f)

## [4.0.2](https://github.com/payplug/magento-hyva-checkout/releases/tag/v4.0.2) - 2026-08-26

### Main feature
- Add configuration fallback for Tailwind V3

### Added
- Add configuration fallback for Tailwind V3 [#](https://github.com/payplug/magento-hyva-checkout/commit/1c175324fa9ca0fb07bdd6e3b83b28f5008efd8f)

## [4.0.1](https://github.com/payplug/magento-hyva-checkout/releases/tag/v4.0.1) - 2026-06-20

### Main feature
- Add Payplug module 4.7.2 version support

### Updated
- Dynamize PPRO payment methods [#754](https://github.com/payplug/magento-hyva-checkout/pull/18/changes/6a50dc493f1812d9c66a86b2f163aebeee852934)

### Fixed
- Fix dataset access console error [#779](https://github.com/payplug/magento-hyva-checkout/pull/18/changes/182c068db79e95939037d5c8ba75fa7374742fdc)

**[View diff](https://github.com/payplug/magento-hyva-checkout/compare/v4.0.0...v4.0.1)**

## [4.0.0](https://github.com/payplug/magento-hyva-checkout/releases/tag/v4.0.0) - 2026-06-01

> [!NOTE]
>
> The [previous module](https://github.com/payplug/magento-hyva-theme) including developments for both the theme and the checkout is now deprecated.
> Starting from this release, developments on this module now only include the Hyvä Theme compatibility developements.
> Hyvä Checkout compatibility developments are available on the [https://github.com/payplug/magento-hyva-checkout](payplug/magento-hyva-checkout) dedicated module.

### Main feature
- Add Payplug module 4.7.0 version support
- Add new payment methods : Bizum, Scalapay and Wero

### Added
- Add error message generic class [#715](https://github.com/payplug/magento-hyva-checkout/pull/13/changes/3d10b7939d80607cc9729227c608fdb09b39d0f8)
- Add new payment methods : Bizum, Scalapay and Wero [#587](https://github.com/payplug/magento-hyva-checkout/pull/13/changes/4a0f93a38eb28e490982c71dbec5dfe16b1905ac)
- Add url provider for external lib urls [#587](https://github.com/payplug/magento-hyva-checkout/pull/13/changes/5bc3b5432dc7432f908c141392648926ad93d863)

### Changed
- Normalize payment methods render sizes [#715](https://github.com/payplug/magento-hyva-checkout/pull/13/changes/c35420c74f44b6c37bd3167b155205c127b3eb22)
- Update Payplug module supported version [#587](https://github.com/payplug/magento-hyva-checkout/pull/13/changes/943eb818b96be8214062d0314709f35b680bf4f9)

### Removed
- Remove residual Sofort and Giropay payment methods [#587](https://github.com/payplug/magento-hyva-checkout/pull/13/changes/334a98bdf054cca5b11bce3d31e3a87b80ba566a)
