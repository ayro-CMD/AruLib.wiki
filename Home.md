
---

## `WIKI.md`

```markdown
# AruLib Wiki

Welcome to the AruLib wiki! This documentation provides details on the backported and stubbed APIs, how to extend the library, and guidelines for porting addons from Retail to WoW 3.3.5.

## Table of Contents

- [Home](#home)
- [Installation](#installation)
- [API Reference – Backported](#api-reference--backported)
- [API Reference – Stubbed](#api-reference--stubbed)
- [How to Extend AruLib](#how-to-extend-arulib)
- [Porting Guide: Retail to Wrath](#porting-guide-retail-to-wrath)
- [FAQ](#faq)
- [Contributing](#contributing)

---

## Home

AruLib is a compatibility library that aims to bridge the gap between Retail WoW (Midnight) and Wrath of the Lich King (3.3.5). It provides real implementations for APIs that can be emulated in Lua and safe stubs for APIs that cannot.

The library is designed to be lightweight and modular. Addons can opt in by depending on AruLib and using the backported functions directly.

---

## Installation

1. Copy the `AruLib` folder into `World of Warcraft\Interface\AddOns\`.
2. Ensure LibStub is available (or remove the LibStub dependency in `AruLib.toc` and manually set up the global).
3. In your addon's `.toc`, add:
