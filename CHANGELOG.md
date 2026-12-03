# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.2] - 2026-12-03

### Added

- The block's image now becomes the car post's featured image, and the image is attached to the car post (set as its parent). The image is found by the block's `imageId`, then by matching `imageUrl` to an existing Media Library item, and finally by importing `imageUrl` into the Media Library. This runs whenever a car post's status changes, which includes every save, not only the first publish. Added for MCP-driven car imports.
- New helper functions `tucker_find_tucker_block_attrs_in_content()` and `tucker_find_tucker_block_attrs_recursive()` find the first Tucker block in a post, including blocks nested inside rows or columns.
- `GitHub Plugin URI` and `Primary Branch` plugin headers, for updates from GitHub.

### Changed

- Detail labels are now maroon (`#800000`) to match the site's theme red; they were dark blue (`#1e3a8a`).
- The `carNotes` attribute is now stored in the block's comment delimiter instead of being read back from the saved `div.car-notes` HTML. This lets content written outside the editor, such as MCP imports, set the notes directly.

## [0.2.1] - 2026-07-30

### Fixed

- The carNumber block attribute was not being updated on post save when the Tucker block was nested inside another block (e.g. a Kadence row). The block search now walks the full block tree recursively so the attribute is found and updated regardless of nesting depth.
- Replaced the anonymous closure used for the recursive block walk with a named top-level function (`tucker_set_car_number_in_blocks`) and removed all by-reference variable passing.

## [0.2.0] - 2026-07-30

### Added

- Rich text support for the car notes field, including formatted links and basic formatting.
- Front-end rendering for the saved notes content so rich HTML appears correctly on the site.

### Changed

- Updated the block save/serialization flow so notes and block attributes persist correctly.
- Added automatic syncing from a car post title in the form "Tucker nnnn" to the block's carNumber value, the gallery shortcode category, and the post slug.
- Added inline documentation to help future PHP contributors understand the sync logic.

## [0.1.1] - 2026-07-10

### Added 

- Initial release. 
- Add CHANGELOG