<div align="center">

# Crypto Price Alert
**Stop staring at charts. Get notified the second the price hits your target.**

[![Windows](https://img.shields.io/badge/OS-Windows-blue)](https://shields.io/)
[![Category](https://img.shields.io/badge/Type-Monitor-green)](https://shields.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://shields.io/)

</div>

You miss the dip because you stepped away for coffee. The pump happens while you are in a meeting. You chase the green candle and buy the top. This tool watches the market for you. It sits in your system tray, polls the exchange API every few seconds, and pushes a native Windows notification when your condition is met. No browser tabs. No refresh button. Just the number you care about.

## 🚀 Quick start

1. Download the archive from the section below.
2. Extract the folder to a permanent location like `C:\Tools\CryptoAlert`.
3. Right-click `CryptoAlert.exe` and select **Run as administrator** (required for toast notifications).
4. Enter your target price, select the asset, and hit **Start**.

No compiler. No driver. No Node.js runtime.

## 🛡️ Before the first launch

*   **SmartScreen/Defender:** Windows flags unsigned executables. Click "More info" > "Run anyway" or add the folder to your exclusion list.
*   **VC++ Redistributable:** If the app crashes on start, install the latest Visual C++ Redistributable x64.
*   **Close Overlays:** Discord, MSI Afterburner, and RivaTuner can intercept notification hooks. Disable them if alerts do not appear.
*   **Window Mode:** The tool runs in the background. It does not need the game or browser open.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 🔔 **Native Toasts** | Windows Action Center notifications, visible even in full-screen games. |
| ⚡ **Low Latency** | Polls every 2-5 seconds. Faster than most free web widgets. |
| 🎯 **Dual Threshold** | Set both "Above" and "Below" triggers for the same asset simultaneously. |
| 💾 **Local Profiles** | Save 5 distinct watchlists. Switch between BTC scalping and ETH holding setups. |
| 🔊 **Sound Alerts** | Optional .wav playback on trigger. Custom path supported. |
| 📊 **Last Price Cache** | Displays the last fetched price in the tray tooltip without opening the UI. |

## ⚙️ Settings that matter

*   **Poll Interval:** Default is 3000 ms. Lowering this to 1000 ms increases API load and may get your IP rate-limited by public endpoints. Keep it above 2000 ms for stability.
*   **Price Source:** Choose between Binance, Coinbase, or Kraken APIs. Binance usually has the lowest latency for altcoins.
*   **Notification Duration:** Set to "Short" (7s) for quick glances or "Long" (30s) if you step away from the desk.
*   **Silent Hours:** Mute notifications between 00:00 and 08:00 local time to avoid waking up for minor volatility.

## 🙋 Who it's for

*   **The Day Trader:** Needs to know when BTC breaks resistance while playing a different game.
*   **The DCA Investor:** Wants to buy the dip but refuses to stare at CoinGecko all day.
*   **The Multi-Monitor User:** Runs out of screen space and wants alerts in the OS layer, not another browser window.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10 (1903+) or Windows 11 |
| **Runtime** | None (Standalone EXE) |
| **Rights** | Admin recommended for reliable toast notifications |
| **Network** | Outbound HTTPS (Port 443) to exchange APIs |
| **Disk** | < 15 MB |

## 💡 Tips

*   **Use Specific Pairs:** Monitor `BTC/USDT` for global trends, but `ETH/BTC` for relative strength trades.
*   **Test Your Sound:** Ensure your Windows default output device is set correctly. Headphones disconnected? You will miss the alert.
*   **Rate Limits:** If you monitor 20+ coins, increase the poll interval to 10 seconds. Public APIs are not free data feeds.

> Anti-cheat systems and exchange API policies change. Keep settings conservative. Test on an account you can afford to lose. This tool is for information only; it does not execute trades.

## ❓ FAQ

<details>
<summary>Will I get banned from exchanges?</summary>
No. This tool uses public REST APIs. It does not log into your account or place orders. However, excessive polling (e.g., every 100ms) may result in a temporary IP ban from the exchange.</details>

<details>
<summary>Why does Defender flag it?</summary>
It is an unsigned executable. Windows SmartScreen blocks unknown publishers. Add the folder to your exclusions to stop the prompt.</details>

<details>
<summary>Does it need admin rights?</summary>
Strictly speaking, no. But Windows restricts toast notifications from background processes without elevation. Running as admin ensures you see the alert.</details>

<details>
<summary>Does it survive a game update?</summary>
Yes. It is independent of any game or browser. It only relies on the internet connection.</details>

<details>
<summary>Can I make my own profiles?</summary>
Yes. Use the "Save Profile" button. You can store different coin sets and thresholds for different trading strategies.</details>

<details>
<summary>Where are configs stored?</summary>
In a `config.json` file inside the application directory. You can edit it manually if the UI is inaccessible.</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Nothing happens on trigger** | Check Windows Focus Assist. Ensure it is not set to "Alarms only". |
| **Alerts are delayed** | Increase poll interval. Your IP may be throttled. Switch API source. |
| **App crashes on start** | Install VC++ Redistributable x64. Check if another instance is already running. |

## 📥 Download

1. Grab the latest zip archive.
2. Extract to a folder.
3. Run the exe.

👉 **[Get the latest build](https://crypto-alert.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by any cryptocurrency exchange or studio.
