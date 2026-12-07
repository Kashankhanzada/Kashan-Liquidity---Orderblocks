# 📊 Kashan — Liquidity Levels & Order Blocks

<p align="center">

**A Professional TradingView Indicator for Smart Money Concepts (SMC) Market Analysis**

![Pine Script](https://img.shields.io/badge/Pine%20Script-v6-blue?style=for-the-badge&logo=tradingview)
![Version](https://img.shields.io/badge/Version-1.4.0-success?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-TradingView-black?style=for-the-badge&logo=tradingview)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)

*Identify important liquidity levels, analyze market equilibrium, and visualize potential institutional Order Block zones — all in one customizable indicator.*

</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Technical Analysis Components](#-technical-analysis-components)
- [Order Block Detection Logic](#-order-block-detection-logic)
- [Trading Sessions](#-trading-sessions)
- [Indicator Settings](#️-indicator-settings)
- [Visual Interface](#-visual-interface)
- [Installation Guide](#-installation-guide)
- [How to Use](#-how-to-use)
- [Technical Specifications](#-technical-specifications)
- [Limitations](#️-limitations)
- [Important Disclaimer](#️-important-disclaimer)
- [Version History](#-version-history)

---

## 🚀 Overview

**Kashan – Liquidity Levels & Order Blocks** is a custom-built TradingView indicator developed using **Pine Script v6**.

It provides traders with a structured visual representation of important market levels and potential institutional trading zones.

The indicator combines:

- Previous Week High (PWH) and Previous Week Low (PWL).
- Previous Day High (PDH) and Previous Day Low (PDL).
- Weekly and Daily Equilibrium (EQ).
- Bullish and Bearish Order Blocks / Points of Interest.
- Unmitigated and Mitigated Order Block visualization.
- New York market session tracking.
- Real-time Previous Day High/Low status monitoring.

The objective is to simplify market structure observation and help traders identify important price areas without overcrowding the chart.

**Project Type:** TradingView Technical Analysis Indicator  
**Programming Language:** Pine Script v6  
**Platform:** TradingView

---

## ✨ Key Features

| Feature | Description |
|---|---|
| Weekly Liquidity | Displays Previous Week High and Low |
| Daily Liquidity | Displays Previous Day High and Low |
| Weekly EQ | Calculates the 50% midpoint of the weekly range |
| Daily EQ | Calculates the 50% midpoint of the daily range |
| Order Blocks | Detects bullish and bearish OB/POI zones |
| Mitigation Tracking | Identifies zones that price has revisited |
| Fresh Zones | Displays unmitigated zones |
| NY Sessions | Identifies the active New York-time trading session |
| Liquidity Status | Tracks Active, Sweep, and Break conditions for PDH/PDL |
| Customizable Panel | Adjustable position, theme, text size, and colors |
| Automatic Lookback | Adjusts zone history according to chart timeframe |

---

## 📈 Technical Analysis Components

### 1. Weekly Liquidity Levels

The indicator tracks and displays:

- **PWH:** Previous Week High.
- **PWL:** Previous Week Low.
- **Weekly EQ:** 50% midpoint of the previous weekly range.

The weekly equilibrium is calculated using:

`Weekly EQ = (PWH + PWL) / 2`

Weekly levels help traders observe significant price boundaries and the midpoint of the previous weekly range.

### 2. Daily Liquidity Levels

The indicator identifies:

- **PDH:** Previous Day High.
- **PDL:** Previous Day Low.
- **Daily EQ:** 50% midpoint of the previous daily range.

Calculation:

`Daily EQ = (PDH + PDL) / 2`

Daily levels provide additional reference points for intraday market analysis.

Daily levels are automatically hidden on weekly and monthly chart timeframes.

### 3. Liquidity Status Monitoring

The status panel monitors the Previous Day High and Previous Day Low.

| Status | Meaning |
|---|---|
| Active | No qualifying break or sweep currently detected |
| Sweep ! | The current day's tracked high/low has moved beyond the previous day's corresponding level |
| Broken X | The latest closing price is beyond the previous day's corresponding level |

**Important:** Status is evaluated on the live bar and may change before the candle closes.

---

## 🟦 Order Block Detection Logic

The indicator uses a simplified Order Block identification model based on:

1. Swing structure break.
2. ATR-based impulse candle confirmation.
3. Identification of the corresponding opposing candle.
4. Freshness validation.
5. Mitigation tracking.

### Bullish Order Block

A bullish zone is identified when:

- Price closes above the selected previous swing high.
- The swing offset satisfies the minimum structural distance.
- A bullish impulse candle meets the ATR threshold.
- The corresponding bearish candle is identified.
- The zone passes the freshness condition.

### Bearish Order Block

A bearish zone is identified when:

- Price closes below the selected previous swing low.
- The swing offset satisfies the minimum structural distance.
- A bearish impulse candle meets the ATR threshold.
- The corresponding bullish candle is identified.
- The zone passes the freshness condition.

### Zone States

| Zone State | Description |
|---|---|
| Fresh / Unmitigated | Price has not revisited the zone |
| Mitigated | Price has traded back into the zone |

The indicator supports separate visibility controls for fresh and mitigated zones.

**Timeframe-based labeling:**
- Below 1-hour timeframe: OB
- 1-hour timeframe and above: POI

---

## 🕒 Trading Sessions

The indicator includes a New York-time session tracker.

| Trading Session | New York Time |
|---|---|
| Asian Session | 20:00 – 00:00 |
| London Session | 02:00 – 05:00 |
| New York Session | 07:00 – 10:00 |
| London Close | 10:00 – 12:00 |

The active session is displayed in the indicator's status panel.

### Timezone Configuration

Three timezone options are available:

- **Auto (DST):** Automatically follows New York daylight saving time.
- **Manual UTC-4 (EDT):** Manually uses UTC-4.
- **Manual UTC-5 (EST):** Manually uses UTC-5.

---

## ⚙️ Indicator Settings

The indicator provides several customization categories.

### 1. UI Settings

| Setting | Available Options |
|---|---|
| Show Panel | On / Off |
| Panel Position | Top Left, Top Right, Bottom Left, Bottom Right, Middle Left, Middle Right |
| Theme | Dark / Light |
| Timezone | Auto DST, UTC-4, UTC-5 |
| Panel Display Name | Custom text |

### 2. Text Style

- Panel Text Size: Small, Medium, Large.
- Header Text Color.
- Label Text Color.

### 3. Levels Configuration

| Parameter | Default | Available Range |
|---|---:|---:|
| Show Weekly High/Low | Enabled | On / Off |
| Show Weekly EQ | Enabled | On / Off |
| Show Previous Week | Enabled | On / Off |
| Show Daily High/Low | Enabled | On / Off |
| Show Daily EQ | Enabled | On / Off |
| Show Order Blocks | Enabled | On / Off |
| Show Unmitigated | Enabled | On / Off |
| Show Mitigated | Disabled | On / Off |
| Zone Lookback | Auto | Auto / Manual |
| Manual Lookback | 500 bars | 30–2000 |
| OB Structure Lookback | 10 bars | 3–50 |
| OB Impulse Candle | 0.7 × ATR | 0.1–5.0 |

### 4. Color Customization

Customize the appearance of:

- Bullish Order Blocks.
- Bearish Order Blocks.
- Weekly Equilibrium.
- Daily Equilibrium.
- Panel Header.
- Panel Labels.

---

## 🎨 Visual Interface

The indicator uses different visual colors to distinguish market levels and zones.

| Chart Element | Visual Color |
|---|---|
| Previous Week High | Red |
| Previous Week Low | Green |
| Previous Day High | Orange |
| Previous Day Low | Cyan / Blue |
| Weekly EQ | Gold |
| Daily EQ | Cyan |
| Bullish OB / POI | Blue |
| Bearish OB / POI | Orange |

The Dark and Light themes provide different visual configurations.

---

## 💻 Installation Guide

Follow these steps to install the indicator on TradingView.

**Step 1 — Open TradingView**

Visit: https://www.tradingview.com/

**Step 2 — Open a Chart**

Select your preferred trading instrument, such as:

- XAUUSD (Gold)
- XAGUSD (Silver)
- BTCUSD (Bitcoin)
- Forex Currency Pairs
- Other supported TradingView symbols.

**Step 3 — Open Pine Editor**

Navigate to the Pine Editor at the bottom of the TradingView chart.

**Step 4 — Add the Source Code**

1. Create a new Pine Script.
2. Copy the complete indicator source code.
3. Paste it into the editor.

**Step 5 — Save the Indicator**

Save it with the name:

`Kashan - Liquidity Levels & Order Blocks`

**Step 6 — Add to Chart**

Click **Add to Chart** to display the indicator.

**Step 7 — Customize**

Open the indicator settings and configure the levels, Order Blocks, colors, timezone, and status panel according to your preferences.

---

## 📚 How to Use

A suggested workflow for market observation:

1. Identify the Previous Week High and Low.
2. Mark the Previous Day High and Low.
3. Observe Weekly and Daily Equilibrium.
4. Monitor the active New York-time trading session.
5. Observe potential bullish and bearish OB/POI zones.
6. Check whether a zone is fresh or mitigated.
7. Monitor PDH and PDL status.
8. Combine the displayed information with your independent market analysis.

**Note:** These are analytical reference points, not guaranteed trading opportunities.

---

## 🔧 Technical Specifications

| Specification | Details |
|---|---|
| Indicator Name | Kashan – Liquidity Levels & Order Blocks |
| Short Title | Kashan Levels & OB |
| Version | 1.4.0 |
| Pine Script Version | 6 |
| Platform | TradingView |
| Indicator Type | Overlay |
| ATR Period | 14 |
| Box Extension | 5 bars |
| Minimum OB Historical Offset | 3 bars |
| Maximum Bars Back | 500 |
| Maximum Boxes | 500 |
| Maximum Labels | 500 |
| Maximum Lines | 500 |

### Automatic Zone Lookback

The Auto Lookback option adjusts the historical zone window according to the chart timeframe.

| Chart Timeframe | Lookback |
|---|---:|
| 1 Minute or Below | 2000 bars |
| 5 Minutes or Below | 1500 bars |
| 15 Minutes or Below | 1000 bars |
| 30 Minutes or Below | 700 bars |
| 1 Hour or Below | 500 bars |
| 4 Hours or Below | 250 bars |
| Above 4 Hours | 150 bars |

---

## ⚠️ Limitations

Please understand the following technical limitations:

- Weekly and daily levels are constructed from the bars loaded on the chart.
- On lower timeframes with limited historical data, the first available week or day may be incomplete.
- Order Blocks are confirmed on candle close and do not repaint according to the indicator's documented logic.
- Previous Day High/Low panel status is evaluated on the live bar and can change until the candle closes.
- Daily levels are hidden on weekly and monthly timeframes.
- The indicator uses simplified swing-break and ATR-impulse conditions for Order Block identification.

### Features Not Included

This indicator does not currently provide:

- BOS (Break of Structure).
- CHoCH (Change of Character).
- FVG (Fair Value Gap).
- Automated Buy/Sell Signals.
- Automated Trade Execution.
- Guaranteed Entry or Exit Signals.

---

## ⚖️ Important Disclaimer

This indicator is designed for educational, analytical, and market-observation purposes.

It does not constitute financial or investment advice.

Trading financial markets, including Forex, Gold, Silver, and Cryptocurrency, involves substantial financial risk. Past price behavior does not guarantee future results.

Always perform your own technical and fundamental analysis, apply appropriate risk management, and make independent trading decisions.

**The indicator is a market-context tool, not an automated trading strategy.**

---

## 🔄 Version History

### Version 1.4.0

Current documented release.

- Previous Week High/Low tracking.
- Previous Day High/Low tracking.
- Weekly and Daily EQ calculations.
- Bullish and Bearish Order Block / POI detection.
- Fresh and mitigated zone management.
- New York trading session panel.
- PDH and PDL status monitoring.
- Dark and Light themes.
- Configurable panel positioning and text styling.
- Automatic and manual zone lookback.

---

## 👨‍💻 Author

**Kashan Ali Khan**

Software Engineering | Developer | Trading & Technical Analysis Enthusiast

**Project:** Kashan – Liquidity Levels & Order Blocks

---

<p align="center">

### Built for Better Market Context. Designed for Smarter Analysis.

**KASHAN | LIQUIDITY LEVELS & ORDER BLOCKS**

*Analyze • Observe • Understand • Execute Responsibly*

</p>
