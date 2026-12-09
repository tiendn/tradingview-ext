# TradingView Element Blocker

Chrome extension (Manifest V3), version 1.2.0.

## Installation

1. Clone this repository or download and extract its ZIP archive.
2. Open `chrome://extensions/` in Chrome.
3. Enable Developer mode.
4. Click **Load unpacked** and select the repository folder containing `manifest.json`.
5. Reload TradingView.

## Behavior

The extension injects CSS at `document_start` on tradingview.com and its subdomains. It hides elements with the exact, case-sensitive IDs `NProBK28y1dm14qsK_Ylg` and `overlap-manager-root`, and the `div[data-dialog-name="gopro"]` selector, including elements inserted later. It does not collect data or make network requests.

To change blocked selectors, edit `hide.css`, reload the extension, then reload TradingView. CSS does not penetrate shadow roots or unrelated cross-origin frames.

**Warning:** Hiding `overlap-manager-root` may also hide menus, dialogs, tooltips or other overlays on TradingView. The extension has not been tested against the live TradingView page.
