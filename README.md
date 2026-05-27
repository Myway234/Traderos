# 📊 TraderOS — Trading Command Center

**All-in-one trading journal, risk calculator, and psychology tracker**

A professional-grade trading dashboard designed to help disciplined traders build systems before profits. Track every trade, calculate risk precisely, monitor your psychology, and enforce trading rules.

## 🎯 Features

### 📊 **Dashboard**
- Real-time account statistics (balance, win rate, rules broken)
- Equity curve preview
- Pre-trade checklist
- Recent trade history at a glance

### 📝 **Trade Journal**
- Document every trade with pair, setup, risk, and result
- Add detailed notes about your emotions and decisions
- Complete journal log with history tracking
- Local storage for your trading data

### 🧮 **Risk Calculator**
- Calculate exact position size based on account and risk %
- Determine stop loss in pips
- Automatically compute lot size
- Broker-agnostic calculations

### ⏱️ **Trading Sessions**
- Track London and New York session times (EAT timezone)
- Best focus window indicator
- Prevents early/boredom entries

### 🧠 **Psychology Tracking**
- Mood selection before trading (Neutral, Confident, Revenge, Tired, Calm)
- Mind dump journal for emotional states
- Link psychology to trade outcomes

### 🛡️ **Trading Rules**
- Define non-negotiable trading rules
- Checklist for rule compliance
- Rule break log with reflection notes

### 🖼️ **Screenshot Storage**
- Upload chart evidence (before/after)
- Validate your setups
- Demo version stores file names only

## 🚀 Getting Started

### Live Demo
Visit: **[TraderOS Live](https://myway234.github.io/Traderos/)**

### Local Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/Myway234/Traderos.git
   cd Traderos
   ```

2. Open `index.html` in your browser:
   ```bash
   # MacOS
   open index.html
   
   # Linux
   xdg-open index.html
   
   # Windows
   start index.html
   ```

3. Or use a local server:
   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # Using Node.js
   npx http-server
   ```

## 💾 Data Storage

- **Demo Version**: Uses browser `localStorage` (persists on your device)
- **Production Ready**: Connect to:
  - Firebase Firestore
  - Supabase
  - Your own backend API

## 🎨 Design

- **Dark theme** optimized for late-night trading
- **Responsive** - works on desktop, tablet, and mobile
- **Performance** - zero dependencies, pure vanilla JS
- **Accessibility** - WCAG compliant

## 🛠️ Customization

Edit the following sections in `index.html`:

### Trading Sessions Times
```javascript
// Line ~340 - Update for your timezone
<strong>10:00 - 19:00 EAT</strong>
```

### Account Balance & Stats
```javascript
// Line ~290 - Update demo values
<div class="stat-value">$1,250</div>
```

### Trading Rules
```javascript
// Line ~470 - Customize your rules
<label class="check-item"><input type="checkbox"> I only trade London / New York sessions</label>
```

## 📊 The Trading Philosophy

> **"Build discipline before profits."**

This tool enforces:
1. **Journaling** - Every trade documented
2. **Risk Management** - Never risk more than calculated
3. **Psychology Awareness** - Emotions affect trades
4. **Rule Compliance** - No rules = no trading (gambling instead)
5. **Session Discipline** - Trade only when liquidity is alive

## 🤝 Contributing

Found a bug? Have a feature idea?
- Open an [Issue](https://github.com/Myway234/Traderos/issues)
- Submit a [Pull Request](https://github.com/Myway234/Traderos/pulls)

## 📜 License

MIT License - Feel free to use, modify, and distribute

## 🙌 Support

If TraderOS helps your trading, consider:
- ⭐ Starring this repo
- 🔄 Sharing with other traders
- 💬 Providing feedback

---

**Remember:** The market doesn't care about your emotions. Your rules do.

*Built with discipline. Designed for traders.*
