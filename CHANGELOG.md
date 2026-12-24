# Changelog

## 2.8.1

The export now includes ISBN, MPN, stock location, virtual product data and accessories. Discounts, supplier references and image alt texts are exported correctly, and dated discounts no longer abort the export.

### Added

- Columns for ISBN, MPN and stock location.
- Columns for virtual products (the "File URL" column is always empty).
- Column for accessories.

### Changed

- The package can be installed directly as a zip file in PrestaShop.
- The license text (OSL-3.0) is now part of the package.

### Fixed

- A discount with a start or end date no longer aborts the export.
- Discount percent and discount dates are no longer empty.
- Supplier reference, "Depends on stock" and image alt texts are now exported.
- Products without a discount no longer cause PHP warnings.

### Removed

- The "Meta keywords" column, which PrestaShop no longer supports.

### Security

- Values that a spreadsheet would run as a formula are now neutralized.
