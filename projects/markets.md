[Home](../README.md) · [Shop systems](./shops.md) · [Arabic AI tools](./ai.md) · **Market scanners** · [Finance software](./finance.md) · [Arabic + English apps](./apps.md) · [Devices and sensors](./devices.md)

# Market scanners · ماسحات السوق

The code for these projects is private, so I describe what each one does. Names are general and leave out the client.

These tools find and test signals. They are not financial advice, and I make no claims about profit.

<a id="orderflow-tracker"></a>

<br>

<img src="../assets/p/orderflow-tracker.svg" alt="Order-flow signal tracker. Watches four exchanges and pings your phone. Working." width="100%">

- Builds reversal candles from live trades
- Joins volume from Binance, Bybit, Bitget and OKX
- Shows why each signal fired or missed

<div dir="rtl">

بيجمع صفقات 4 منصات مباشرة وبيبعث تنبيه لما يكتمل النمط.

</div>

TypeScript, SQLite, PWA · [Ask about this project](mailto:h.sawalma@gmail.com?subject=About%3A%20Order-flow%20signal%20tracker)

<a id="reversal-scanner"></a>

<br>

<img src="../assets/p/reversal-scanner.svg" alt="Reversal scanner. Flags the moment a trend turns. Built." width="100%">

- Scans the most traded Binance perpetuals
- Alerts on Telegram and a local dashboard
- Can replay past days to check itself

<div dir="rtl">

بيراقب أنشط العملات وبينبّه لحظة انعكاس الاتجاه.

</div>

Python, Telegram · [Ask about this project](mailto:h.sawalma@gmail.com?subject=About%3A%20Reversal%20scanner)

<a id="session-screener"></a>

<br>

<img src="../assets/p/session-screener.svg" alt="Session screener. Which coin is awake right now?. Working." width="100%">

- Sorts pairs by Asian, European or US session
- Funding, open interest and volume on one row
- Read-only: no keys and no trading

<div dir="rtl">

تطبيق ماك بيبيّن كل عملة بأي جلسة سيولتها أعلى.

</div>

Electron · [Ask about this project](mailto:h.sawalma@gmail.com?subject=About%3A%20Session%20screener)

<a id="pattern-engine"></a>

<br>

<img src="../assets/p/pattern-engine.svg" alt="Candle pattern engine. Finds a pattern, then follows it to the end. Working." width="100%">

- Live detection on Binance futures
- Tracks each signal from entry to close
- Dashboard with analytics and a simulator

<div dir="rtl">

بيكتشف نمط شمعة معيّن وبيتابع كل إشارة من الدخول للإغلاق.

</div>

TypeScript, MongoDB, Redis · [Ask about this project](mailto:h.sawalma@gmail.com?subject=About%3A%20Candle%20pattern%20engine)

<a id="orderflow-lab"></a>

<br>

<img src="../assets/p/orderflow-lab.svg" alt="Order-flow lab. Scores signals and tests them on the past. Built." width="100%">

- Score out of 100, with the reasons shown
- Uses funding, open interest and liquidations
- Backtests on historical data

<div dir="rtl">

بيعطي كل إشارة علامة من 100 مع السبب، وبيختبرها على بيانات سابقة.

</div>

Python, Docker · [Ask about this project](mailto:h.sawalma@gmail.com?subject=About%3A%20Order-flow%20lab)

<a id="volume-profile"></a>

<br>

<img src="../assets/p/volume-profile.svg" alt="Volume profile signals. Shows where the most trading happened. Built." width="100%">

- Point of control and value area per candle
- Score from 1 to 10
- Filters by coin, timeframe and score

<div dir="rtl">

إشارات مبنية على أكثر سعر صار عليه تداول، مع تقييم من 1 إلى 10.

</div>

Node.js, MongoDB · [Ask about this project](mailto:h.sawalma@gmail.com?subject=About%3A%20Volume%20profile%20signals)

<a id="volume-backtester"></a>

<br>

<img src="../assets/p/volume-backtester.svg" alt="Volume pattern tester. Would this pattern have worked?. Built." width="100%">

- Tests volume patterns on Binance pairs
- Results on interactive charts
- Performance figures for each test

<div dir="rtl">

بيختبر أنماط الحجم على بيانات سابقة وبيعرض النتيجة على الشارت.

</div>

TypeScript, MongoDB · [Ask about this project](mailto:h.sawalma@gmail.com?subject=About%3A%20Volume%20pattern%20tester)

<a id="multi-scanner"></a>

<br>

<img src="../assets/p/multi-scanner.svg" alt="Multi-exchange scanner. Spot and futures in one view. Built." width="100%">

- Binance spot, Binance futures and MEXC
- Eight kinds of technical signal
- Web dashboard

<div dir="rtl">

بيراقب أكثر من سوق مع بعض وبيعرض الإشارات بلوحة وحدة.

</div>

TypeScript, Python · [Ask about this project](mailto:h.sawalma@gmail.com?subject=About%3A%20Multi-exchange%20scanner)

<a id="position-size"></a>

<br>

<img src="../assets/p/position-size.svg" alt="Position size calculator. Size and leverage before you enter. Built." width="100%">

- Reads the account balance
- Counts trading fees
- Works on the phone

<div dir="rtl">

بتحسب حجم الصفقة والرافعة قبل الدخول، مع الرسوم.

</div>

Node.js · [Ask about this project](mailto:h.sawalma@gmail.com?subject=About%3A%20Position%20size%20calculator)

<a id="halal-checker"></a>

<br>

<img src="../assets/p/halal-checker.svg" alt="Halal coin checker. Looks up the ruling for each listed coin. Built." width="100%">

- Goes through every USDT pair on Binance
- Asks a specialist Telegram bot
- Saves status and source to a spreadsheet

<div dir="rtl">

بيفحص عملات المنصة وبيحفظ الحكم مع مصدره بملف.

</div>

Python · [Ask about this project](mailto:h.sawalma@gmail.com?subject=About%3A%20Halal%20coin%20checker)

<a href="mailto:h.sawalma@gmail.com?subject=About%3A%20Market%20scanners"><img src="../assets/contact.svg" alt="See one you need? Write to me and name the project." width="100%"></a>

[Home](../README.md) · [Shop systems](./shops.md) · [Arabic AI tools](./ai.md) · **Market scanners** · [Finance software](./finance.md) · [Arabic + English apps](./apps.md) · [Devices and sensors](./devices.md)
