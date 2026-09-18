# App Store download entry

Verified on 2026-09-18 (Asia/Shanghai).

## Public availability

- Apple Lookup API, United States: app `6811481524`, bundle `com.szlab.AppLane`, version `1.0.0`, minimum macOS `14.0`, price `$0.99`.
- The public [App Store page](https://apps.apple.com/us/app/applane/id6811481524?mt=12) visibly displays AppLane, its Mac compatibility, price, and a “View in Mac App Store” action.
- Apple Lookup API, China mainland: `resultCount: 0`. Availability was only confirmed for the United States; the site states that availability varies by App Store region.

## Website changes

- Both homepages now use a Mac App Store download link as the primary action and retain the routing explanation as the secondary action.
- Every localized page has a download link in its footer.
- Release copy displays version `1.0.0` and the macOS 14 requirement.
- The release label and description stack vertically to keep the longer copy readable at narrow widths.

## Verification

- `npm run verify`: static build succeeded; all 10 HTML pages, localized routes, local assets, and script boundaries passed existing checks.
- `git diff --check`: passed.
- Browser review: Chinese desktop homepage; Chinese and English at 320 CSS pixels, with document width equal to viewport width and both action buttons measuring 292 × 46 pixels.
- Clicking the English homepage download button opened the correct public AppLane product page.
- Independent read-only code review found no blocking issues.

Publishing uses the existing GitHub Pages workflow triggered by a push to `main`.
