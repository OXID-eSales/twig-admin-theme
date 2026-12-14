# Change Log for OXID Twig admin theme

## v3.3.0 - Unreleased

### Deprecated
- Translations `EXCEPTION_PARENT_VERSION_UNSPECIFIED`, `EXCEPTION_UNSPECIFIED_PARENT_VERSIONS`, `EXCEPTION_PARENT_VERSION_MISMATCH` and `EXCEPTION_PARENT_THEME_NOT_FOUND`
- Translations `LANGUAGE_BASESSLURL`, `SHOP_MALL_SHOPSSLSHOPURL` and `SHOP_CONFIG_SETORDELETELANGUAGESSLURL`

### Fixed
- AOC table reloads overriding a chosen sorting and hiding the assigned start category
- Fixed help buttons not working on admin pages with the WYSIWYG editor [#0008001](https://bugs.oxid-esales.com/view.php?id=8001)

## v3.2.0 - 2026-10-06

### Added
- Support custom column formatters in AOC table widget

### Fixed
- Fixed field controls incorrectly enabled for unsaved and inherited selection lists [#0007837](https://bugs.oxid-esales.com/view.php?id=7837)
- Escape the customer URL field value in the admin user form
- Fixed setting an assigned category as main on a product [#0007953](https://bugs.oxid-esales.com/view.php?id=7953)

## v3.1.0 - 2026-04-08

### Added
- New translation for the HTML Sanitizer warning

### Fixed
- Fixed menu item counter for vendor-specific menu sections [PR-10](https://github.com/OXID-eSales/twig-admin-theme/pull/10)
- Fixed wrong product picture counter showing 13 instead of 12 [PR-14](https://github.com/OXID-eSales/twig-admin-theme/pull/14)
- Improved discount quantity help text to clarify display behavior based on "From" value [#0007907](https://bugs.oxid-esales.com/view.php?id=7907) [PR-15](https://github.com/OXID-eSales/twig-admin-theme/pull/15)

## v3.0.1 - 2025-11-10

### Fixed
- Fixed popup window for assigning categories to attribute.

## v3.0.0 - 2025-10-13

### Changed
- Missing VAT number prefix input in country form [#0007205](https://bugs.oxid-esales.com/view.php?id=7205)

### Removed
- Remove opt-out for sending shop information
- Remove YUI library usage
- Obsolete dynscreen_local.xml file
- "negative" from german translations of `SKIPDISCOUNTS` constants

### Fixed
- Product attribute link "Create Attribute in new window" to be opened in same window [#0005798](https://bugs.oxid-esales.com/view.php?id=5798)
- Clarified description and help text for voucher calculate once option [PR-12](https://github.com/OXID-eSales/twig-admin-theme/pull/12)
- Fixed unclear translations  [PR-13](https://github.com/OXID-eSales/twig-admin-theme/pull/13)
