<h1 align="center">Corporate Earnings</h1>
<p align="center">
  <img src="src/images/icon.png" width="75" height="75" alt="Corporate Earnings icon"/>
</p>

<p align="center">
  <em>A browser extension that displays earnings, fundamentals, and charts in a MarketSmith-style layout.</em>
</p>

> Actively maintained fork of [`huskytrader/corporate-earnings`](https://github.com/huskytrader/corporate-earnings), updated for current browser APIs and financial data sources.

### Features (v3.4.0)
* **Interactive TradingView Candlestick Chart** — Real-time price updates, volume histogram, and Daily/Weekly/Monthly timeframes.
* **EPS & Sales Bar Visualizer** — Quarterly and annual SVG bar charts with instant tab switching and smart scaling (auto-formats sales in billions when revenue exceeds $1,000M).
* **Institutional Overview & Deep-Dive Tabs** — Company profile, live price & change, key metrics, profitability ratio cards (Gross/Operating/Net Margin, ROE, ROA, P/S), plus **Insiders**, **News**, and **Institutions** tabs.
* **Fiscal Year & Quarterly Tables** — Clean, compact tables alongside the chart in a split dashboard layout.
* **Dotted Ticker Support** — Handles symbols like `BRK.B` and `BF.B`.

### Installation Instructions
**Google Chrome / Microsoft Edge / Brave**
1. Download the [latest ZIP from GitHub](https://github.com/algotrade-na/corporate-earnings/archive/main.zip) (or grab a tagged build from the [Releases page](https://github.com/algotrade-na/corporate-earnings/releases)).
2. Unzip the file and you should have a folder named `corporate-earnings-main`.
3. In Chrome/Edge/Brave, go to the extensions page (`chrome://extensions`, `edge://extensions`, or `brave://extensions`).
4. Enable **Developer Mode**.
5. Drag the `corporate-earnings-main` folder onto the page (or click **Load unpacked**) to import it. Do not delete the folder afterwards.
6. Click the extension icon in the toolbar and enter a stock symbol in the popup dialog.

### Troubleshooting
* Make sure to read [FAQ](FAQ.md).
* If earnings data doesn't appear on top of the page, try refreshing the page and/or turning off your adblocker.
* On Windows, make sure you extract the ZIP file (`Extract All...`) rather than opening it directly. Ensure the folder you load into Chrome contains `manifest.json`.

### Credits
* Originally created by [@huskytrader](https://twitter.com/huskytrader) ([`huskytrader/corporate-earnings`](https://github.com/huskytrader/corporate-earnings)).
* Maintained in this fork at [`algotrade-na/corporate-earnings`](https://github.com/algotrade-na/corporate-earnings). If you find it useful, consider starring the repo!

### Disclaimer
* This software is provided for educational purposes only and is provided "AS IS", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the software or the use or other dealings in the software.
