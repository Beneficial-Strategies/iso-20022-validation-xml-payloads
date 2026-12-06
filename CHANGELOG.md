# Changelog

The versions of this package have three parts, `design.breaking.compatible`: the first changes with a redesign, the second with a change that breaks existing users, the third with every other change. Newest first. Each entry is written from the issues closed since the previous release.

## 1.1.0 (2026-12-06)

* Breaking change: Requires Primitives 1.2.0, Factory 1.1.0, Messages 1.1.0, Records 1.1.0 and Validation.Xml 1.1.0, in which code sets are numbered from one as the ISO 20022 specification does (#13).
* Changed: First stable release: validate raw XML and JSON payloads off a queue, depending on the stable Validation.Xml 1.0.0 and Primitives 1.1.1 (#10).

## 1.0.0 (2026-10-25)

* Changed: First stable release: validate raw XML and JSON payloads off a queue, depending on the stable Validation.Xml 1.0.0 and Primitives 1.1.1 (#10).

## 1.0.0-alpha (2026-10-23)

* Added: The first version of the package.
