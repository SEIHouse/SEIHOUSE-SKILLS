---
name: seihouse-mobile-viewport
description: Build or repair native-style mobile app screens with a locked viewport, a safe-area header, and a floating bottom navigation dock. Use when a mobile screen must fit without vertical scrolling.
metadata:
  version: "2.1.0"
  last_updated: "2026-12-11"
---

# SEIHouse Mobile Viewport

## Lock the shell

- Size the mobile shell with `height: 100dvh` and `overflow: hidden`. Keep the
  document stationary. Give the header and floating bottom navigation dock
  separate reserved space within that viewport. Include the rendered bar heights,
  the dock's floating gap, and the device safe-area insets in those bounds.
- Use a three-row grid or equivalent so the content occupies the space between
  the chrome. With grid, use `minmax(0, 1fr)` for the middle row. Include left and
  right safe-area insets where needed, especially in landscape.
- Keep the main pane fixed vertically. Avoid `overflow-y: auto` or `scroll`
  on the document, shell, or main pane. Treat clipped content as a layout defect.

## Design for the available space

- Fit the primary task and controls on the first screen. On short viewports or
  with larger text, adjust the composition and group secondary content into tabs,
  paged views, or separate detail screens. Keep essential controls readable and
  reachable.
- Use horizontal scrolling for related items when side-to-side browsing fits the
  interaction. Confine it to the relevant row or panel and make additional items
  discoverable and reachable without a swipe-only gesture.

## Verify the fit

Check a narrow phone, a short viewport, and any supported orientation. Try long
content, larger text, and the keyboard if the screen has inputs. Confirm the
document stays still, the header and dock stay clear of content, and users can
reach every required action through the screen's layout or navigation.
